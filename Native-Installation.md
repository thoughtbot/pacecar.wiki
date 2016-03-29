### Native Installation (Ubuntu/Debian or OS X)

1. Install Ruby

  - rbenv:

    ```bash
    rbenv install 2.1.2
    ```

  - RVM:

    ```bash
    echo ruby-2.1 > .ruby-version
    echo ldsliving > .ruby-gemset
    cd ..
    cd ldsliving
    ```

1. Install Elasticsearch and other dependencies

  - OS X

    ```bash
    $ brew install elasticsearch
    ```

    (Note: you might have to download Java 1.7 because it is required to install elasticsearch.)

  - Linux:

    ```bash
    sudo apt-get install elasticsearch libcurl4-openssl-dev postgresql python-pip ansible
    sudo pip install awsebcli
    ```

1. If necessary, create a Postgres user:

  ```bash
  psql
  ```

  ```sql
  CREATE USER ldsliving;
  CREATE USER rails;
  ALTER USER ldsliving WITH CREATEDB;
  ```

1. Set the correct hostname, user, and password in `config/database.yml`.  Do not commit these changes.

  ```yml
  development:
    adapter: postgresql
    database: <%= ENV['POSTGRES_DB']       || 'ldsliving' %>
    host:     <%= ENV['POSTGRES_HOST']     || 'ldsliving' %> # Change to localhost
    username: <%= ENV['POSTGRES_USER']     || 'rails' %>     # Change to your database user
    password: <%= ENV['POSTGRES_PASSWORD'] || 'ldsliving' %> # Change to your database password

  test:
    adapter: postgresql
    host: localhost
    database: ldsliving_test
    username: ldsliving      # Change to your database user
    password: ldsliving      # Change to your database password
  ```

1. Add these lines to `config/elasticsearch.yml`:

  ```yml
  development:
    url: http://localhost:9200

  test:
    url: http://localhost:9200
  ```

1. Install gems

  ```bash
  bundle install
  ```

1. Initialize the database

  ```bash
  rake db:create
  rake db:migrate
  rake db:setup
  ```

1. Start Elasticsearch

  - OS X
    ```bash
    elasticsearch
    ```

  - Linux:
    ```bash
    sudo service elasticsearch start
    ```

1. Start the web server

  ```bash
  bundle exec foreman s
  ```

  To use a different port:

  ```bash
  bundle exec puma -C config/puma.rb -p 3009 # Or any other port >= 1024
  ```

## Data

1. Copy products images folder (might not be necessary?)

  ```bash
  scp -r ubuntu@stage.ldsliving.com:/home/ubuntu/ldsliving/current/public/images/products/ ./public/images/products
  ```

1. Download database dump

  - From stage (probably out of date)

    ```bash
    # About 160MB copied with compression, 550MB uncompressed
    ssh ubuntu@stage.ldsliving.com 'gzip -c `ls -1t ~/ldsliving/shared/ldslivingpgdump* | head -n1`' | gzip -dc > /var/tmp/ldslivingpgdump.sql
    ```

  - From elsewhere

    Ask another developer for the location of the database dump.

1. Restore the database from the dump

  ```bash
  psql -d ldsliving -f /var/tmp/ldslivingpgdump.sql # Adjust path to wherever you saved the database dump
  ```

1. Run migrations and add an admin user

  ```bash
  rake db:migrate
  rake db:seed
  ```