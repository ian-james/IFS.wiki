# Configuration
A few things need to be changed before you can get started with IFS. This document outlines what is required to get the system running once all the dependencies are installed.

If you used the provided installation script, then you can skip to [Running IFS](#running-ifs) unless something went wrong.

## System changes
### Web server
By default IFS runs on `localhost:3000`, but this may not be desirable if you're running an instance seriously. See [Running on a different port](#running-on-a-different-port).

The following is a basic example of an Nginx configuration that should get you running on a domain _without_ SSL. See [this guide](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04) to secure your site with LetsEncrypt.

```nginx
# ifs.example.com
server  {
    listen 80;
    server_name ifs.example.com;
    
    root /path/to/ifs;
    
    location / {
        proxy_pass https://localhost:3000; # or another port, see below
    }
}

```

### SQL
You'll need a MySQL server and client to work with IFS. If you do not already have MySQL or equivalent (MariaDB) installed, on a Debian-based system, run:

```
sudo apt install mysql-server
```

And follow the prompts to set up a database user with a strong password. IFS will store the database user's password in plaintext in `ifs/config/databaseConfig.js`, so it is recommended to secure your installation and set up a new (non-root) MySQL user for IFS.

## IFS Configuration
### Running on a different port
By default, IFS runs on port `:3000`. You may wish to change this if other services on your server bind to this port already.

In `ifs/config/index.js`, modify line 17 to fit your needs. It looks like this:
```javascript
var port = process.env.PORT || 3000; // change 3000 to a different value if required
```

### Database configuration
Once MySQL is set up, edit `ifs/config/databaseConfig.js` and change lines 5 and 6 to reflect your MySQL user and password. Example config:

```javascript
module.exports = {
    'connection': {
        'host': 'localhost',
        'user': 'ifs-user',
        'password': 'strongUniquePassword',
        'connectionLimit': 500
    },
    'database' :  'IFS',
    'users_table' : 'users',
    'raw_feedback_table' : 'rawFeedback',
    'survey_table': 'survey',
    'survey_results_table': 'surveyResult',
    'feedback_table':'feedback',
    'users_interation_table': 'usersInteraction',
    'user_feedback_table' : 'userFeedback',
    'preferences_table': 'preferences'
};
```

### Creating SQL tables
To create SQL tables, simply run:
```
node ifs/config/createDatabase.js
```

# Running IFS
Once everything is configured, make sure that a `redis-server` background process is running.
To run IFS simply execute the following:
```
npm start
```