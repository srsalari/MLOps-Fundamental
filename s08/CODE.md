# Session 8 Code Walkthrough

In Session 7 we made one model `@champion`. In this session we turn that model into a **web service (REST API)** with FastAPI. Any other program (a website, a mobile app, and so on) can send the details of one customer over HTTP and get the churn probability back.

The files of this session:

- `churn/api.py`: the API itself. This is the most important and most complex file of the course.
- `scripts/check_contract.py`: compares the API input with the signature of the `@champion` model.
- `tests/test_api.py`: eleven tests that run without a server.
- The `examples/` folder: three example JSON inputs (not code, so it is not explained here).
- `Makefile`: the new targets `contract` and `serve`.

How it connects to other sessions: to connect to MLflow, `api.py` uses `churn/registry.py` (Session 7), namely `connect` and `check_download_setting`. In later sessions this same code goes into a Docker image and then onto Kubernetes.

The comments inside the files are short; this file explains everything in more detail.

---

## The big picture: the path of one `/predict` request

```text
client --JSON--> middleware (timing + log)
                    -> pydantic (Customer): bad input? -> 422 and stop
                    -> predict(): the loaded model in app.state
                    -> Prediction (JSON) + counter and histogram
```

The model is loaded **only once**, when the server starts (in `lifespan`), not for every request.

---

## File `churn/api.py`

**What the file does:** It loads the `@champion` model from the Registry and serves it with these endpoints:

| Address | Purpose |
|---|---|
| `GET /health` | Is the process alive (liveness) |
| `GET /ready` | Is the model ready (readiness), with code 503 if the model is not loaded |
| `GET /model-info` | The version and `run_id` of the model that is being served now |
| `POST /predict` | The input is one customer (JSON), the output is the churn probability |
| `GET /metrics` | Prometheus metrics |
| `GET /docs` | The interactive documentation that FastAPI builds automatically |

**How to run** (with the MLflow server running and the `.env` variables loaded):

```bash
set -a; source .env; set +a
make serve
```

The command `make serve` is the same as `uv run uvicorn churn.api:app --host 127.0.0.1 --port 8000`.

**Input and output:** The input is HTTP requests and the `@champion` model. The output is JSON answers, JSON logs on stderr, and metrics at `/metrics`.

### Settings from environment variables

```python
# Config comes from environment variables with defaults, so the same code runs on the
# laptop, in Docker and in Kubernetes without editing the file (12-factor style).
MODEL_URI = os.environ.get("MODEL_URI", "models:/churn@champion")
THRESHOLD = float(os.environ.get("PREDICT_THRESHOLD", "0.5"))  # env values are always str
```

The settings come from environment variables and have default values. This way the same code runs on a laptop, in Docker and in Kubernetes without editing the file (the 12-factor method). The values of environment variables are always strings, so we convert `THRESHOLD` with `float`.

### Prometheus metrics: Counter and Histogram

```python
# Prometheus metrics live at module level: they must be created ONCE per process.
# Counter only goes up. The label "churn" ("true"/"false") splits it into two series.
PREDICTIONS = Counter("churn_predictions_total", "Predictions served", ["churn"])
# Histogram counts how many observations fell into time buckets (to see slow requests).
LATENCY = Histogram("churn_predict_seconds", "Time spent in model.predict_proba")
```

We have two kinds of metrics:

- A `Counter` only goes up (it never goes down). The label `churn` with the value `"true"` or `"false"` splits it into two separate series, so we can ask "how many churn predictions did we have and how many stay predictions".
- A `Histogram` counts how many observations fell into each time range (bucket). With it you can see slow requests, for example "95 percent of predictions took less than 5 milliseconds".

Why at module level? Each metric must be created **only once** per process. If it is created inside a function, creating it a second time ends with the error "Duplicated timeseries". In the monitoring sessions Prometheus collects these two metrics and Grafana shows them.

### JSON log

```python
class JsonFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        entry = {"ts": self.formatTime(record), "level": record.levelname, "event": record.msg}
        # We pass extra fields as log.info("x", extra={"fields": {...}}); logging stores
        # them as record.fields. getattr(..., {}) = empty dict when a log has no extras.
        entry.update(getattr(record, "fields", {}))
        return json.dumps(entry)
```

Why JSON? Only a person can read a text log. Tools such as Loki or Elasticsearch understand JSON logs field by field, so you can, for example, search for all requests with `status=500`. A `Formatter` in Python decides how each log record is turned into text. We send extra fields with `extra={"fields": {...}}`, and `getattr(..., {})` is for logs that have no extra fields.

```python
log = logging.getLogger("churn.api")
_handler = logging.StreamHandler()
_handler.setFormatter(JsonFormatter())
log.addHandler(_handler)
log.setLevel(logging.INFO)  # INFO and above (INFO, WARNING, ERROR) are printed
log.propagate = False  # do not also send records to the root logger (no duplicate lines)
```

We create a named logger, give it a handler (output to stderr) with the JSON format, and set `propagate = False` so that each line is not printed twice (once as JSON and once as normal text). For the same reason we put the `--no-access-log` option for uvicorn in the `Makefile`.

### Class `Customer`: the input contract and `extra="forbid"`

```python
class Customer(BaseModel):
    # extra="forbid": an unknown field (e.g. "discount") is an error, not silently ignored.
    # json_schema_extra: puts EXAMPLE in the /docs page so "Try it out" is pre-filled.
    model_config = ConfigDict(extra="forbid", json_schema_extra={"examples": [EXAMPLE]})

    # Field(ge=0, le=120): "greater or equal 0" and "less or equal 120" (a sanity range).
    tenure_months: float = Field(ge=0, le=120)
    monthly_charges: float = Field(gt=0, le=500)  # gt = strictly greater than 0
    # Literal[...]: only these exact strings are accepted (a closed set of categories).
    contract: Literal["month-to-month", "one-year", "two-year"]
    internet_service: Literal["dsl", "fiber", "none"]
    payment_method: Literal["card", "bank_transfer", "cash"]
    support_calls: int = Field(ge=0, le=50)  # int: 1.5 is rejected (the signature says long)
```

This class defines the shape of the `/predict` request. pydantic compares every incoming JSON with it. If a field is missing, extra, of the wrong type, or has a number out of range, you get a 422 error (Unprocessable Entity) and **the model is not called at all**. That means bad data never reaches the model.

Important points:

- The option `extra="forbid"`: an unknown field (for example `discount`) is an error. Without this option pydantic would silently ignore it, and the client would think the discount affects the prediction.
- The constraint `Field(ge=0, le=120)`: a sensible range. `ge` means greater than or equal, and `le` means less than or equal. `gt` means strictly greater.
- The type `Literal[...]`: only these exact strings are accepted (a closed set of categories). `weekly` is rejected for `contract`.
- The field `support_calls: int`: the value `1.5` is rejected, because the model signature says the type of this column is `long` (an integer).
- The option `json_schema_extra`: puts the `EXAMPLE` sample on the `/docs` page, so that the "Try it out" button is pre-filled.

### Class `Prediction`

```python
class Prediction(BaseModel):
    churn_probability: float
    churn: bool
    threshold: float
    model_version: str
```

The shape of the `/predict` answer: the probability, the yes-or-no decision, the threshold that was used, and the model version. The model version is in the answer so that, if `@champion` changes later, you can tell which version gave each prediction.

### Function `contract_mismatches`

```python
SIGNATURE_TYPES = {"double": float, "float": float, "long": int, "integer": int, "string": str}
```

```python
    problems = []
    # dict comprehension: {"tenure_months": float, ..., "contract": Literal[...]}
    fields = {name: f.annotation for name, f in Customer.model_fields.items()}
    for col in signature_inputs:
        # SIGNATURE_TYPES.get(...) gives None for a type we do not know (always a mismatch)
        name, expected = col["name"], SIGNATURE_TYPES.get(col["type"])
        if name not in fields:
            problems.append(f"missing field '{name}' ({col['type']})")
            continue  # nothing to compare for this column, go to the next one
        actual = fields.pop(name)  # pop = remove, so what is left at the end is "extra"
        # A Literal[...] field is a string in JSON; its __origin__ is `Literal`.
        actual = str if getattr(actual, "__origin__", None) is Literal else actual
        if actual is not expected:
            problems.append(f"field '{name}' is {actual.__name__}, signature says {col['type']}")
    # Whatever remains in `fields` was never seen in the signature.
    problems += [f"extra field '{name}' (not in the signature)" for name in fields]
    return problems
```

The model signature is the list of columns and the type of each column. This function compares `Customer` with it and finds three kinds of mismatch:

1. A column exists in the model but not in `Customer` (`missing field`).
2. The type of a field differs from the type of the column, for example `int` against `double`.
3. A field exists in `Customer` that the model does not know (`extra field`).

The trick of the algorithm: it puts the `Customer` fields in a dict, and every time it sees a signature column it pulls it out of the dict with `pop`. What is left in the dict at the end is the extra fields. The output is a list of problems, and an empty list means the API and the model agree. Because this function does not call MLflow, it is easy to test.

### Function `load_registered_model`: resolving the alias once

```python
    check_download_setting()  # without this env variable load_model would hang forever
    client = connect()
    path = uri.removeprefix("models:/")  # "churn@champion" or "churn/3"
    if "@" in path:
        name, alias = path.split("@")  # unpack the two parts
        mv = client.get_model_version_by_alias(name, alias)  # alias -> a concrete version
    else:
        name, version = path.split("/")
        mv = client.get_model_version(name, version)
    # Load by number, not by alias: exactly the version we just resolved.
    model = mlflow.sklearn.load_model(f"models:/{name}/{mv.version}")
    return model, {"uri": uri, "name": name, "version": str(mv.version), "run_id": mv.run_id}
```

Why do we "resolve" the alias once? An alias is a movable label. If we load `models:/churn@champion` directly and someone runs `promote` at that same moment, part of the work could be done with the old version and part with the new one. So we first ask which version number the alias points to now, and then we load **that same number** (`models:/churn/3`). We also keep the version number for `/model-info` and the log.

Two address forms are supported: `models:/churn@champion` (with an alias) and `models:/churn/3` (with a version number).

The first line, `check_download_setting()`, is the same guard from Session 7. Without the variable `MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false`, the model download from a laptop hangs forever without any error. If there is a problem, the guard or `connect` raises `SystemExit`; this point becomes important in the `lifespan` section.

The function returns a tuple: the model itself (a sklearn Pipeline) and a dict with `uri`, `name`, `version` and `run_id`.

### Function `create_app(loader)`: the testing trick

```python
def create_app(loader: Callable = load_registered_model) -> FastAPI:
```

Why is everything inside one function and why does it take a `loader` parameter? **For testing.** In the tests, instead of `load_registered_model` (which connects to MLflow) we give a small function that returns a local model. The rest of the code is exactly what runs in production. This pattern is called simple "dependency injection".

The last line of the file creates an `app` with the real loader, which uvicorn runs:

```python
# The real app that `uvicorn churn.api:app` imports. Importing does NOT load the model:
# that happens in `lifespan`, when the server starts.
app = create_app()
```

Importing the file does not load the model; loading happens in `lifespan`, when the server starts. For this reason the tests can import the file without connecting to MLflow.

#### `lifespan`: loading the model at startup, and why `SystemExit` is caught

```python
    @asynccontextmanager
    async def lifespan(app: FastAPI):
        # Start in the "not ready" state: no model yet. /ready will answer 503 until set.
        app.state.model, app.state.info = None, {"uri": MODEL_URI}
        start = time.perf_counter()  # perf_counter = accurate clock for measuring durations
        try:
            app.state.model, app.state.info = loader(MODEL_URI)
        except (Exception, SystemExit) as e:  # stay alive but NOT ready
            # SystemExit is not an Exception subclass, and check_download_setting/connect
            # raise it, so it must be listed explicitly. If we did not catch it, the whole
            # server would die; Kubernetes would restart it again and again (crash loop)
            # instead of just reporting "not ready".
            log.error("model_load_failed", extra={"fields": {"uri": MODEL_URI, "error": str(e)}})
        else:  # runs only if the try block had no exception
            secs = round(time.perf_counter() - start, 2)
            # {**a, "k": v} = a new dict with everything from a plus one more key
            log.info("model_loaded", extra={"fields": {**app.state.info, "seconds": secs}})
        yield  # the server runs (and serves requests) while we are suspended here
```

`lifespan` is code that runs when the server starts and stops. Whatever comes before `yield` runs once at startup (here, loading the model). Whatever comes after it runs at shutdown (here, nothing). We put the model in `app.state` so that all the endpoints can reach it and it is not loaded again for every request, because loading takes a few seconds.

The steps:

1. First we set the "not ready" state: `model = None`. Until the model is loaded, `/ready` answers 503.
2. We take the start time so we can log the load duration.
3. We call `loader(MODEL_URI)`. If it succeeds, the model and its information replace the initial values, and the `model_loaded` log is written with the load duration (the `else` block).
4. If it fails, the `model_load_failed` log is written with the error text.

**Why do we catch `SystemExit` explicitly?** This is a subtle and important point:

- The class `SystemExit` is **not** a subclass of `Exception` (it is a subclass of `BaseException`). So `except Exception` does not catch it.
- But `check_download_setting()` and `connect()` (from Session 7) raise exactly `SystemExit` when there is a problem. The reason was that in a script we wanted a clean message without a traceback.
- If this exception is not caught, the whole server dies. In Kubernetes, a process that dies is started again and dies again (a crash loop), and all you see is that the pod keeps restarting.
- By catching it, the service **stays alive but is not ready**: `/health` answers 200, and `/ready` and `/predict` answer 503. The cause is written in the JSON log.

In the real experiment of this session: when the MLflow server was down and we started the API, `/ready` was 503. After we started MLflow, `/ready` **was still 503**, because the model is loaded only at startup. You must restart the API. This point comes back in the Kubernetes session: the readiness probe keeps traffic away from this version, and a restart or rollout loads the model.

#### Registering the `Instrumentator` and `/metrics`

```python
    app = FastAPI(title="Churn inference API", version="0.6.0", lifespan=lifespan)
    # Adds the /metrics endpoint with HTTP metrics (http_requests_total, latency...) and
    # also exposes our own PREDICTIONS / LATENCY from the default Prometheus registry.
    Instrumentator().instrument(app).expose(app, include_in_schema=False)
```

The `Instrumentator` tool adds the `/metrics` address. This address has the ready-made HTTP metrics (such as `http_requests_total`) and also our own `PREDICTIONS` and `LATENCY`, because they are registered in the default Prometheus registry. The option `include_in_schema=False` hides it from the `/docs` page.

#### Middleware `access_log`

```python
    @app.middleware("http")
    async def access_log(request: Request, call_next):
        start = time.perf_counter()
        response = await call_next(request)  # run the real endpoint and wait for its response
        ms = round((time.perf_counter() - start) * 1000, 1)  # seconds -> milliseconds
        fields = {"method": request.method, "path": request.url.path}
        log.info("request", extra={"fields": {**fields, "status": response.status_code, "ms": ms}})
        return response
```

A middleware is code that runs around every request: before the endpoint, the endpoint itself (`call_next`), and after it. Here we only measure the time and, after the response is ready, write one log line (method, path, status and milliseconds). **We deliberately do not log the request body**, because it may contain a customer's personal data.

#### Endpoints `/health` and `/ready`: liveness versus readiness

```python
    @app.get("/health")
    def health() -> dict:
        return {"status": "ok"}

    @app.get("/ready")
    def ready(request: Request) -> dict:
        # request.app.state: the same object the lifespan filled at startup
        if request.app.state.model is None:
            raise HTTPException(503, "model not loaded")
        return {"status": "ready", "model_version": request.app.state.info["version"]}
```

These two endpoints look similar but answer two different questions, and the difference is one of the important questions of the class:

- **Process health (liveness, address `/health`):** "Is the process alive?" It deliberately does not depend on the model. If it does not answer, Kubernetes **restarts** the process. If it depended on the model, a temporary MLflow failure would cause endless restarts.
- **Readiness (address `/ready`):** "Am I ready to take requests?" It answers 200 only when the model is loaded. Otherwise it answers 503 and Kubernetes **does not send** traffic to this version (but does not restart it either).

A simple rule: liveness is for the decision "should I kill it?" and readiness is for the decision "should I send traffic?".

The object `request.app.state` is the same object that `lifespan` filled at startup.

#### Endpoint `/model-info`

```python
    @app.get("/model-info")
    def model_info(request: Request) -> dict:
        return {**request.app.state.info, "threshold": THRESHOLD}
```

It shows which model is being served: `uri`, `name`, `version`, `run_id` and the decision threshold. After `promote` and a restart, this address shows the new version.

#### Endpoint `/predict`

```python
    @app.post("/predict")
    def predict(customer: Customer, request: Request) -> Prediction:
        model, info = request.app.state.model, request.app.state.info
        if model is None:
            raise HTTPException(503, "model not loaded")
        # The model expects a table: one row, columns named like in the training data.
        X = pd.DataFrame([customer.model_dump()])
        with LATENCY.time():  # records how long the block takes into the histogram
            # predict_proba -> [[P(stay), P(churn)]]; [0, 1] = first row, churn column
            proba = round(float(model.predict_proba(X)[0, 1]), 4)
        # Strictly greater: a probability exactly equal to the threshold counts as "no churn".
        churn = proba > THRESHOLD  # same rule as evaluate.py
        # Label values must be strings: True -> "true"
        PREDICTIONS.labels(churn=str(churn).lower()).inc()
        # Log only the version and the probability, not the customer's data (privacy).
        log.info("prediction", extra={"fields": {"version": info["version"], "proba": proba}})
```

The parameter `customer: Customer` means FastAPI reads the JSON body itself and checks it with pydantic. If it is wrong, this function **does not run at all** (code 422). The output is also checked with `Prediction` and turned into JSON.

The steps inside the function:

1. If the model is not loaded, 503 (a second line of defense, besides `/ready`).
2. The model wants a table, so we turn the customer into a `DataFrame` with one row.
3. The expression `LATENCY.time()` records how long the block took in the histogram.
4. The function `predict_proba` returns two columns, and `[0, 1]` means the first row, the churn probability column.
5. The decision: a probability **strictly greater** than the threshold means churn. If it is exactly equal, it is "not churn". The same rule is in `evaluate.py`.
6. The `PREDICTIONS` counter goes up by one. The label value must be a string, so `True` is turned into `"true"`.
7. The log writes only the version and the probability, not the customer's details (privacy).

---

## File `scripts/check_contract.py`

**What the file does:** It is an "inspection" before deployment. Are the `Customer` fields (what the API accepts from the user) exactly the same as the columns the `@champion` model saw in training (the signature)? If someone adds a new feature to the model but does not change the API, this script gives an error before deployment.

**How to run** (with the MLflow server running):

```bash
make contract
```

**Input and output:** The input is the signature of the `@champion` model. The output is a list of columns and types on the screen, and at the end either `contract OK` or a list of `MISMATCH` lines with exit code 1. No file is written.

```python
# connect() sets the tracking URI as a side effect; we do not need the client it returns.
connect()
# Only the model's metadata (signature) is read here: the model files are NOT downloaded.
signature = mlflow.models.get_model_info(MODEL_URI).signature
# to_dict() gives a list like [{"name": "tenure_months", "type": "double", ...}, ...]
inputs = signature.inputs.to_dict()
```

Only the model metadata (the signature) is read, and the model files are **not** downloaded; that is why this script is fast and does not need the variable `MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD`. We use `connect()` only for its side effect (setting the server address).

```python
for col in inputs:
    print(f"  {col['name']:16} {col['type']}")  # :16 = pad the name to 16 characters (a table)
problems = contract_mismatches(inputs)  # empty list = the API and the model agree
for p in problems:
    print(f"  MISMATCH {p}")
if problems:
    # SystemExit with a string: prints it to stderr and exits with code 1 (fails CI / make)
    raise SystemExit(f"contract does NOT match {MODEL_URI}")
print(f"contract OK: Customer matches the signature of {MODEL_URI}")
```

The comparison logic is in the function `contract_mismatches` in `churn/api.py`; this script only calls it and prints the result nicely. If there is a problem, `SystemExit` with a string message writes it to stderr and exits with code 1, so that `make` and CI notice the failure.

---

## File `tests/test_api.py`

**What the file does:** Eleven tests for the API that work with a small local model and need no MLflow, Docker or network.

**How to run:**

```bash
make test
```

The main trick: `create_app(loader=...)` lets us give a local model instead of loading from MLflow. And `TestClient` simulates an HTTP request without starting a real server (uvicorn).

### Fixed test data

```python
CUSTOMER = {
    "tenure_months": 3,
    "monthly_charges": 95.5,
    "contract": "month-to-month",
    "internet_service": "fiber",
    "payment_method": "card",
    "support_calls": 4,
}
```

A valid request, in the same shape as `Customer`. The error tests spoil one field of this dict. The constant `SIGNATURE` is what MLflow reports as the model signature (the column name and the MLflow type).

### Fixtures `model` and `client`

```python
@pytest.fixture(scope="module")
def model():
    train, _ = split(make(rows=600, seed=1), 0.25, 42)
    X = train.drop(columns=["churn"])
    return build_model(X, C=0.1, max_iter=200).fit(X, train["churn"])
```

The option `scope="module"` means pytest runs this fixture only once and shares the result between all the tests in this file. Training in every test would waste time.

```python
@pytest.fixture
def client(model):
    # loader is a lambda: it ignores the real registry and returns our local model plus
    # a fake info dict (version "7") that we can recognise in the assertions.
    app = create_app(loader=lambda uri: (model, {"uri": uri, "version": "7", "run_id": "local"}))
    with TestClient(app) as c:  # "with" runs the startup (lifespan) that loads the model
        yield c
```

Here you see the `create_app(loader)` trick in action. The `loader` is a `lambda` that ignores the real Registry and returns the local model with the fake version `"7"`. We chose version 7 on purpose so that it is easy to recognize in the assertions. Every test gets a fresh app so that state does not mix between tests. Note: without `with`, the startup step (`lifespan`) does not run and the model is not loaded.

### Tests for health, ready and predict

```python
def test_health_and_ready(client):
    assert client.get("/health").json() == {"status": "ok"}
    assert client.get("/ready").json() == {"status": "ready", "model_version": "7"}
```

Both health endpoints answer 200 when the model is loaded, and the model version is visible in `/ready`.

```python
    r = client.post("/predict", json=CUSTOMER)
    assert r.status_code == 200
    body = r.json()
    assert 0 <= body["churn_probability"] <= 1
    # the decision must follow the same rule as evaluate.py: probability > threshold (0.5)
    assert body["churn"] == (body["churn_probability"] > 0.5)
    assert body["model_version"] == "7"
```

The `/predict` answer must have a probability between 0 and 1, a decision that agrees with the threshold, and it must return the model version.

### The bad-input test with `parametrize`

```python
# parametrize runs the test below once per item: 4 bad inputs, 4 separate test results.
@pytest.mark.parametrize(
    "change",
    [
        {"contract": "weekly"},  # not one of the 3 known values
        {"support_calls": 1.5},  # long in the signature
        {"tenure_months": -1},  # out of range
        {"discount": 10},  # unknown field
    ],
)
def test_bad_input_is_rejected_with_422(client, change):
    assert client.post("/predict", json={**CUSTOMER, **change}).status_code == 422
```

The `parametrize` decorator runs the same test once for each item in the list: four bad inputs and four separate results. Each case tests one of the mechanisms of `Customer`: an unknown category (`Literal`), a wrong type (`int`), out of range (`ge`) and an extra field (`extra="forbid"`). The expression `{**CUSTOMER, **change}` is a copy of the valid customer with only one field spoiled (the keys of `change` overwrite the earlier values).

```python
    body = {k: v for k, v in CUSTOMER.items() if k != "contract"}
    r = client.post("/predict", json=body)
    assert r.status_code == 422
    # FastAPI's error list says where the problem is: in the body, field "contract"
    assert r.json()["detail"][0]["loc"] == ["body", "contract"]
```

A missing field also gives 422, and the error says exactly which field is missing (`loc` means "location of the error").

### The "model did not load" test

```python
    def broken(uri):
        raise SystemExit("MLflow server not reachable")

    with TestClient(create_app(loader=broken)) as c:  # "with" = run the startup (lifespan)
        assert c.get("/health").status_code == 200
        assert c.get("/ready").status_code == 503
        assert c.post("/predict", json=CUSTOMER).status_code == 503
```

This test proves the `lifespan` lesson. The fake `loader` deliberately raises `SystemExit`, because the real `connect()` and `check_download_setting()` do the same. If `lifespan` caught only `Exception`, this test would fail with the whole program dying. The correct result: `/health` is 200, and `/ready` and `/predict` are 503.

### The `/metrics` counter test

```python
    def predictions(text):
        lines = [x for x in text.splitlines() if x.startswith("churn_predictions_total{")]
        # each line looks like: churn_predictions_total{churn="true"} 3.0 -> take the last word
        return sum(float(x.split()[-1]) for x in lines)

    before = predictions(client.get("/metrics").text)
    client.post("/predict", json=CUSTOMER)
    text = client.get("/metrics").text
    assert predictions(text) == before + 1
```

Every successful `/predict` must increase the counter by exactly one. Prometheus counters stay in the memory of this process between tests, so we compare the "before" and "after" values and not the absolute number. The inner function `predictions` adds up the lines of the `/metrics` text (the `true` and `false` labels together).

### The contract test

```python
    assert contract_mismatches(SIGNATURE) == []
    # [*a, b] = a new list: the first five columns plus one changed column (long -> double)
    wrong = [*SIGNATURE[:5], {"name": "support_calls", "type": "double"}]
    assert contract_mismatches(wrong) == ["field 'support_calls' is int, signature says double"]
```

The `Customer` contract matches the correct signature, and if the type of a column changes (`long` to `double`), the function reports exactly that problem.

### The test of loading from the Registry

```python
    # one loop, two URI styles: by alias and by explicit version number
    for uri in ("models:/churn@challenger", "models:/churn/1"):
        loaded, info = load_registered_model(uri)
        assert info["version"] == "1" and info["run_id"] == run_id
        # 3 rows in -> a (3, 2) array out: two probabilities (stay, churn) per row
        assert loaded.predict_proba(test.drop(columns=["churn"]).head(3)).shape == (3, 2)
```

This test creates a temporary Registry with SQLite (no server), registers a model with `register` from Session 7, and then calls `load_registered_model` with both address forms. Both must load the same version 1 and the same run. We set the variable `MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false` with `monkeypatch.setenv`, because the function itself checks it.

---

## File `Makefile`

**What the file does:** This Makefile has the targets of the previous sessions and two new targets.

```makefile
PORT ?= 8000
```

The variable `PORT` is the API port, and its default is 8000. The sign `?=` means "only if it has not been given a value before". You can change it with `make serve PORT=9000`.

```makefile
contract:
	uv run python scripts/check_contract.py
```

Target `contract`: compares the API input with the signature of the `@champion` model.

```makefile
serve:
	uv run uvicorn churn.api:app --host 127.0.0.1 --port $(PORT) --no-access-log
```

Target `serve`: starts the API with uvicorn on localhost. The expression `churn.api:app` means "in the module `churn.api`, run the object `app`". The option `--no-access-log` turns off uvicorn's own access log, because the API has its own JSON log (the middleware `access_log`). To run it you need `@champion` and the variables of the `.env` file.

The command lines must start with a TAB, not spaces.

---

## Questions to think about

1. If `lifespan` had only `except Exception` and MLflow was down, what would happen in Kubernetes? Why is `SystemExit` not in this group?
2. If `/health` depended on the model being loaded, like `/ready`, what would a few minutes of MLflow downtime do to the service?
3. Why did we put `extra="forbid"`? If a client sent the field `discount` and pydantic silently ignored it, what misunderstanding could happen?
