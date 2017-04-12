# Configuration
A few things need to be changed before you can get started with IFS. This document outlines what is required to get the system running once all the dependencies are installed.

If you used the provided installation script, then you can skip to [Running IFS](#running-ifs) unless something went wrong.

## System changes
### Ports
IFS requires that traffic is allowed through at least the following ports:
 
 * `6379` for Redis
 * `3000` for Node
 * `4000` for Redis Job UI

On Ubuntu-based systems, you can unblock these ports easily by running the following:
```
sudo ufw allow 6379
sudo ufw allow 3000
sudo ufw allow 4000
```

### Web server
By default IFS runs on `localhost:3000`, but this may not be desirable if you're running an instance seriously.

The following is a basic example of an Nginx configuration that should get you running on a domain _without_ SSL. See [this guide](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04) to secure your site with LetsEncrypt.

```nginx
# ifs.example.com
server  {
    listen 80;
    server_name ifs.example.com;
    
    root /path/to/ifs;
    
    location / {
        proxy_pass https://localhost:3000;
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
### Database configuration
Once MySQL is set up, edit `ifs/config/databaseConfig.js` and change lines 5 and 6 to reflect your MySQL user and password. Example config:

```javascript
module.exports = {
    'connection': {
        'host': 'localhost',
        'user': 'ifs-user',
        'password': 'strongRandomPassword',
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
Once everything is configured, to run IFS simply execute the following:
```
npm start
```