With `pyRiemann-qiskit`, there is the possibility to use Firestore as a remote database to cache results.

# Setup a NoSql database

[Get started](https://firebase.google.com/docs/firestore/quickstart) with Google Firebase and create your first NoSql Firestore database.

You can start filling your database, by following this schema:

![image](https://user-images.githubusercontent.com/6229031/198364211-fe7cc10d-76ed-4a16-8c62-cbb7f0c05100.png)

However, the only required field to get started is to create a collection with the name 'datasets'.

# Get a certificate with credentials

Go to `Settings > Service Accounts` and click on `Generate new private key`:

![image](https://user-images.githubusercontent.com/6229031/198365864-5143cfe2-4fb1-4173-8654-7cf1ad795761.png)

Save the JSON file on your local machine and copy its content to `pyriemann_qiskit/utils/firebase_cert.py`.

Additionally, you can copy the certificate to your GitHub fork of this repository to benefit from the Firebase cache on your pipelines.
To do so, go to `Settings > Secret` and then add a secret call `FIREBASE_CERTIFICATE`:

![image](https://user-images.githubusercontent.com/6229031/198366672-75aad190-ca4d-4ddf-8cae-d61dadac323a.png)

Before pasting your JSON credential as a value for this secret, it is necessary to inline it and replaces r'\n' with '\n' in the `private_key` field.
More detail [here](https://stackoverflow.com/questions/73917887/solved-firebase-credentials-as-python-environment-variables-could-not-deserial).

