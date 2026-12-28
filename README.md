# Google Cloud Platform examples

Small, independent examples for Google Cloud, in Python, Node.js and PHP. Each folder shows one task.

## Scheduled tasks

- `app-cron/`: page called every minute, which returns a random visit record
- `cron-job/`: scheduled task that writes to Cloud SQL and Datastore and reads BigQuery
- `Cron_BigQuery_CloudStorage/`: scheduled export of a BigQuery table to Cloud Storage

## Databases

- `bigtable-insert-data/`: creation of a Bigtable table and insertion of sensor readings
- `spanner-insert-data/`: insertion of two related tables into Spanner
- `node-mysql-proxy/` and `php-mysql-proxy/`: connection to Cloud SQL through its proxy
- `query-firbase-firestore/`: queries on the Firebase database and on Firestore

## Data processing and messages

- `dataflow-beam/`: word count with Apache Beam on Dataflow
- `python-pubsub/`: publication of messages on Pub/Sub, with pull and push reception

## Functions triggered by an event

- `node-cf-firestore/`: counter updated when a document is added to Firestore
- `node-sharp-resize-storage/`: thumbnail created when an image arrives in Cloud Storage
- `sendmail-node-cloud-function/`: e-mail sent with Nodemailer or SendGrid

## Web applications on App Engine

- `rest-api-books-static/`, `rest-api-books-sqlite/` and `rest-api-books-sql/`: the same book API with data in memory, in SQLite and in Cloud SQL
- `node-express-multiservice/`: two services in one application
- `flask-file-transfer/`: three ways to download a file from Cloud Storage
- `flask-devserver/`: Flask server with automatic reload
- `dialogflow-extract/`: log of the messages of a Dialogflow chatbot
- `nodejs-bitbucket/`: deployment from Bitbucket Pipelines

## Use of an example

1. Open the folder and install its packages, with `pip install -r requirements.txt` or `npm install`.
2. Replace the project, bucket and database names in the code with yours.
3. Sign in with `gcloud auth application-default login`.
4. Run the script, or deploy the folder with `gcloud app deploy` when it contains an `app.yaml` file.

The examples date from 2018 to 2022. Several use runtimes that have reached their end of life, such as Node.js 8, so update the versions before you deploy. The passwords in the configuration files are sample values.
