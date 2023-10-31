Software to download

1. psql: an interactive terminal for working with the PostgreSQL database system. PostgreSQL is a powerful, open-source object-relational database system.
2. postman: a popular tool used by developers for testing and interacting with APIs

In this tutorial, I will show you how to setup a database locally, and then deploy a database and modify the code to test and ensure that it works.

Step 1: Start postgreSQL service

```bash
// on linux
sudo service postgresql start

// on mac
brew services start postgresql
```

Step 2:  After installation, PostgreSQL will start automatically. By default, PostgreSQL creates a user named **`postgres`** with role **`postgres`**. Switch to this user (you will need to do so every time):

```bash
sudo -i -u postgres
```

Step 3: Open a psql prompt

```sql
psql
```

Step 4: Create the database:

```python
CREATE DATABASE myappdb;
```

Step 5: Create a user and grant priveledges

```python
CREATE USER myappuser WITH PASSWORD 'password';
GRANT ALL PRIVILEGES ON DATABASE myappdb TO myappuser;
```

Step 6: Exit the psql prompt

```python
\q
```

Step 7: Test the connection

```python
psql -U myappuser -d myappdb -h 127.0.0.1 -W
```

When you have the postgres service running, the connection URL will be as shown below:

```python
DATABASE_URL = 'postgresql://myappuser:password@localhost/myappdb’
```

Step 8: In you vscode terminal (with a dedicated python environment hopefully), install the following libraries:

```bash
pip install Flask Flask-SQLAlchemy psycopg2-binary psycopg2
```

Step 9: Modify the original [[app.py](http://app.py/)](http://app.py) with this code, right under where you initiliaze the app instance. Use the URL from step 3.

```bash
DATABASE_URL = 'postgresql://myappuser:password@localhost/myappdb’ // with your password
app.config['SQLALCHEMY_DATABASE_URI'] = DATABASE_URL
db = SQLAlchemy(app)
```

You will also need the models for each table. This was the model for the user and device tables. Put it under where you initilize the database

```python
class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), unique=True, nullable=False)
    email = db.Column(db.String(120), unique=True, nullable=False)

class Device(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(80), unique=True, nullable=False)
    user_id = db.Column(db.Integer, db.ForeignKey('user.id'), nullable=False)
```

Step 6: Implement the post requests of your APIs. since mine involved creating and registering a user, below is an example:

```python
@app.route('/register_user', methods=['POST'])
def register_user():
    data = request.json
    new_user = User(username=data['username'], email=data['email'])
    db.session.add(new_user)
    db.session.commit()
    return jsonify({'message': 'User registered successfully!'})

@app.route('/register_device', methods=['POST'])
def register_device():
    data = request.json
    new_device = Device(name=data['name'], user_id=data['user_id'])
    db.session.add(new_device)
    db.session.commit()
    return jsonify({'message': 'Device registered successfully!'})
```

Step 7: Create a new file in your root directory named db_setup.py, with the implementation below:

```python
# db_setup.py
from app import app, db

# Push an application context
with app.app_context():
    # This script will create the tables in the PostgreSQL database
    db.create_all()
```

Step 8: Run this file:

```python
python3 db_setup.py
```

Then run the flask app:

```python
flask app.py
```

Step 9: Test the post requests. To do so, open postman. it should look like below:

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/47388c88-b96a-40c4-ab21-6209bd8c6fbd/21476747-09c8-444d-99a9-5ae8440000e0/Untitled.png)

Step 10: Create a new https request by clicking on new in the top left area

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/47388c88-b96a-40c4-ab21-6209bd8c6fbd/4eca585b-db5d-43da-8321-12f8e4278e2c/Untitled.png)

Select http request

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/47388c88-b96a-40c4-ab21-6209bd8c6fbd/661f3dc2-1c1c-43c5-9544-24968948589c/Untitled.png)

Step 11: Switch the request to the post method:

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/47388c88-b96a-40c4-ab21-6209bd8c6fbd/bb078cd3-7be8-44f5-9837-e798c89451cc/Untitled.png)

Step 12: Enter the URL and the corresponding route to the API created in step 6:

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/47388c88-b96a-40c4-ab21-6209bd8c6fbd/4533a1cc-657e-4262-8f2a-506841fd559d/Untitled.png)

Step 13: Go into the headers tab, and make sure there is an entry with the key of Content-Type and the Value of applications/json

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/47388c88-b96a-40c4-ab21-6209bd8c6fbd/4ff44d78-6df5-431e-8d31-278ca2b65181/Untitled.png)

Step 14: In the body tab, select the raw option, then add the corresponding fields that were implemented in step 9:

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/47388c88-b96a-40c4-ab21-6209bd8c6fbd/f1b0317c-959b-41aa-bde8-b15d1fa3fd05/Untitled.png)

Step 15: Send the request. If the request worked, you won’t get an error in the output, as shown

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/47388c88-b96a-40c4-ab21-6209bd8c6fbd/00562918-a9c6-41d9-a727-2e1208b086b5/Untitled.png)

Step 16: Check the database to see if new changes were made to the table. To do so, open the psql cli as shown in step 6:

```python
psql -U myappuser -d myappdb -h 127.0.0.1 -W
```

See if the tables were made from step 7:

```python
\dt
```

with the output: 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/47388c88-b96a-40c4-ab21-6209bd8c6fbd/d956c4cd-8be5-4f73-8a59-c06b854a4f21/Untitled.png)

Then use the following query to see the new entry:

```python
SELECT * FROM "user";
```

With the output:

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/47388c88-b96a-40c4-ab21-6209bd8c6fbd/132c3f3e-abe5-4b77-8b56-cc4ddd4720db/Untitled.png)

Congrats! You have a database connected to the flask app. Now to deploy a database:

Step 16: (optional if do not want to use azure) Deploy on azure.

Step 17: with the database url obtained on whatever cloud hosting platform, export a new environment variable corresponding to such:

```python
export DATABASE_URL='<database_url'
```

Step 18: In the code, modify the DATABASE_URL line to grab from environment variables:

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/47388c88-b96a-40c4-ab21-6209bd8c6fbd/2ed5c645-8064-4eff-88a8-2e7ee481d505/Untitled.png)

Step 19: Test it following the same procedures as steps 7-15.

**Still figuring out how to set up with docker so azure will be happy.**