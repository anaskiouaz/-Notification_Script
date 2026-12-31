
Notification_Script email
=============

this code use Oauth 2.0 to send e-mails through Gmail API

* Install the dependencies 


```
pip install -r requirements.txt
```

Then juste type on your shell : 

```
python main.py
```


Files to provide at the root (not in this repository): `credentials.json` (Google OAuth client) and `recipient.csv` (same columns as `recipient.example.csv`); `token.json` is created at the first login.
