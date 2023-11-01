# Tutorial

## Software to download

1. psql: an interactive terminal for working with the PostgreSQL database system. PostgreSQL is a powerful, open-source object-relational database system.
2. postman: a popular tool used by developers for testing and interacting with APIs

In this tutorial, I will show you how to setup a database locally, and then deploy a database and modify the code to test and ensure that it works.

## Creating the database

Step 1: Start postgreSQL service

```bash
// on linux
sudo service postgresql start

// on mac
brew services start postgresql

// on windows
runas service postgresql start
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

## Reconfigure App

Step 8: In you vscode terminal (with a dedicated python environment hopefully), install the following libraries:

```bash
pip install Flask Flask-SQLAlchemy psycopg2-binary psycopg2
```

Step 9: Modify the original [app.py](http://app.py) with this code, right under where you initiliaze the app instance. Use the URL from step 3.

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

## Testing via Postman

![Untitled](https://github.com/uvic-teach/project-m1-team15/assets/65056763/2745bfc0-15dd-42c3-b59f-6917b01ba0b0)

Step 9: Test the post requests. To do so, open postman. it should look like below:

Step 10: Create a new https request by clicking on new in the top left area

![Untitled 1](https://github.com/uvic-teach/project-m1-team15/assets/65056763/f5031682-0b39-4652-abe7-5786c8bca583)

Select http request

![Untitled 2](https://github.com/uvic-teach/project-m1-team15/assets/65056763/2caccde7-4392-460d-bb06-5054e827419f)

Step 11: Switch the request to the post method:

![Untitled 3](https://github.com/uvic-teach/project-m1-team15/assets/65056763/ed86821e-2eb9-42d7-a3c6-6982e7e279f0)

Step 12: Enter the URL and the corresponding route to the API created in step 6:

![Untitled 4](https://github.com/uvic-teach/project-m1-team15/assets/65056763/ba8f1a21-36e8-4b5d-8136-25fa231c0296)
Step 13: Go into the headers tab, and make sure there is an entry with the key of Content-Type and the Value of applications/json

![Untitled 5](https://github.com/uvic-teach/project-m1-team15/assets/65056763/29c3121a-7140-4d35-a129-cd30b3f43a66)
Step 14: In the body tab, select the raw option, then add the corresponding fields that were implemented in step 9:

![Untitled 6](https://github.com/uvic-teach/project-m1-team15/assets/65056763/d99f0869-0ea7-4b4d-97cc-93f8fd99b711)
Step 15: Send the request. If the request worked, you won’t get an error in the output, as shown

![Untitled 7](https://github.com/uvic-teach/project-m1-team15/assets/65056763/99878fb2-c5be-49ef-8de3-b2324c3b3dfe)
Step 16: Check the database to see if new changes were made to the table. To do so, open the psql cli as shown in step 6:

```python
psql -U myappuser -d myappdb -h 127.0.0.1 -W
```

See if the tables were made from step 7:

```python
\dt
```

with the output: 

![Untitled 8](https://github.com/uvic-teach/project-m1-team15/assets/65056763/e20c7d84-46db-42a8-b930-bdbfa2f6ce47)
05bf232dfa5d/Untitled%208.png)

Then use the following query to see the new entry:

```python
SELECT * FROM "user";
```

With the output:

![Untitled 9](https://github.com/uvic-teach/project-m1-team15/assets/65056763/ee0f4c22-51dd-4e48-89d6-617d63131961)
Congrats! You have a database connected to the flask app. Now to deploy a database:

Step 16: (optional if do not want to use azure) Deploy on azure.

Step 17: with the database url obtained on whatever cloud hosting platform, export a new environment variable corresponding to such:

```python
export DATABASE_URL='<database_url'
```

Step 18: In the code, modify the DATABASE_URL line to grab from environment variables:

![Untitled 10](https://github.com/uvic-teach/project-m1-team15/assets/65056763/b923050f-d99a-47a4-bb4a-09b5801c95f6)
Step 19: Test it following the same procedures as steps 7-15.

**Still figuring out how to set up with docker so azure will be happy.**