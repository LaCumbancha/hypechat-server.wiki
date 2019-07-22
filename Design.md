The main architecture of our Server consists in a Python 3.6 application with a PostgreSQL database. With the SQLAlchemy framework we interconnect these structures, with 3 differents environments: DEV, BETA and PROD.

#### Why Phyton?

We chose Python over NodeJS mainly because our former experience working with this language, both academical and professionally. Nevertheless, Python provides us an environment easier to debug and also easier to develop. It requires fewer lines of code than Nodejs to reach the same result. Last but not least, Python has a friendlier ecosystem to deal with excpetions, used in our app.

#### Why PostgreSQL?

Due to the transactional aspect of our storage, PostgreSQL give us a dynamic and easy solution to our needs. Being an object-relational database management system (ORDBMS), each table and row represents an object and collection of them, so while working with messages, users, teams and many others "static" and "regular" objects, this database provide us all what we need. Also, SQLAlchemy is a very powerfull framework that makes it pretty easy for us to interact with the DB.

#### Extra Servicies

Hypechats server implements an email service which will send emails with different information, like at registration, team invitation and password forget. We use the SMTP library provided by Python. It also implements a notification service with an interconnection with Pyrebase through PyFCM, that sends notifications in many differents workflows.
