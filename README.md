# Credit Ledger

Credit Ledger is a FastAPI app for exploring loan default risk. Enter a sample loan application in the browser to see the model’s estimated probability of default. The app labels a prediction **High Risk** when the probability meets or exceeds the threshold stored with the model.

```mermaid
flowchart LR
    A[Loan application] --> B[POST /predict]
    B --> C[Saved model]
    C --> D[Default probability]
    D --> E[Compare with saved threshold]
    E --> F[Risk label]
```

## Run locally with Docker

From the repository root, run these commands with Docker running in Linux container mode.

```sh
docker build -t credit-risk:local .
docker run --rm -p 127.0.0.1:8000:8000 credit-risk:local
```

Open the [loan application form](http://127.0.0.1:8000/) or the [interactive API docs](http://127.0.0.1:8000/docs). Press Ctrl+C in the terminal to stop the server.

The image includes Python 3.11.9, the packages in `requirements.txt`, the frontend in `static/`, and both saved artifacts, `credit_risk_model.pkl` and `best_threshold.pkl`.

## Use the dashboard

1. Open the homepage. Try the prefilled application first, or enter the applicant’s age, income, housing and employment details.
2. Enter the loan terms and credit history. The loan-to-income ratio updates when you change the amount or income. For example, a loan of 15,000 on an annual income of 60,000 gives a ratio of 0.25.
3. Select **Assess risk**. Read the default probability beside the decision threshold. The label changes to **High Risk** when the probability reaches that threshold.
4. Change a field and submit again to explore how the estimate changes.

## Try a prediction

In the interactive docs, expand **POST /predict**, choose **Try it out**, paste the example below, and select **Execute**. Enter the interest rate as a percentage and the loan-to-income ratio as a fraction.

```json
{
  "person_age": 34,
  "person_income": 65000,
  "person_home_ownership": "RENT",
  "person_emp_length": 5,
  "loan_intent": "PERSONAL",
  "loan_grade": "B",
  "loan_amnt": 8000,
  "loan_int_rate": 11,
  "loan_percent_income": 0.12,
  "cb_person_default_on_file": "N",
  "cb_person_cred_hist_length": 8
}
```

With the included model, this sample returned a default probability of about **2.29%** and a **Low Risk** label. The response includes the probability, numeric prediction (0 or 1), threshold, and label. A request missing a required field returns HTTP 422.

## Deploy on Render

Create a Blueprint from this repository’s `main` branch. The included `render.yaml` configures a Docker web service. For manual setup, choose **Docker** and leave **Root Directory** and **Docker Command** blank. The Dockerfile starts the service with the following command and reads the port supplied by Render.

```sh
exec python -m uvicorn main:app --host 0.0.0.0 --port "${PORT:-8000}"
```
