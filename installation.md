# All Machine

install centos 7 and then 👍 

yum update

yum install nano wget mc ntp

curl https://install.citusdata.com/community/rpm.sh | sudo bash

rm /etc/yum.repos.d/citusdata_community.repo

sudo yum install -y citus_96

sudo yum install -y citus_96-devel

sudo service postgresql-9.6 initdb || sudo /usr/pgsql-9.6/bin/postgresql96-setup initdb

echo "shared_preload_libraries = 'citus'" | sudo tee -a /var/lib/pgsql/9.6/data/postgresql.conf

nano /var/lib/pgsql/9.6/data/postgresql.conf

> listen_addresses = '*'

> max_connections = 151

nano /var/lib/pgsql/9.6/data/pg_hba.conf

> host    all             all             127.0.0.1/32            trust

> host    all             all             IP/24                   trust

> host    all             all             IP/32                   trust


sudo service postgresql-9.6 restart

systemctl restart  postgresql-9.6

chkconfig postgresql-9.6 on

sudo -i -u postgres psql -c "CREATE EXTENSION citus;"

yum install git gcc gcc-c++
yum install postgresql96-devel

git clone https://github.com/aggregateknowledge/postgresql-hll.git

PG_CONFIG=/usr/pgsql-9.6/bin/pg_config make

PG_CONFIG=/usr/pgsql-9.6/bin/pg_config make install

sudo -i -u postgres psql

> CREATE EXTENSION hll;

> SET citus.count_distinct_error_rate to 0.005;

> \dx


su postgres

bin/initdb -D /var/lib/pgsql/9.6/data/worker

echo "shared_preload_libraries = 'citus'" >> /var/lib/pgsql/9.6/data/worker/postgresql.conf

bin/pg_ctl -D /var/lib/pgsql/9.6/data/worker -o "-p 9701" -l /var/lib/pgsql/9.6/data/worker/worker_logfile start

bin/psql -p 9701 -c "CREATE EXTENSION citus;"

nano /var/lib/pgsql/9.6/data/worker/pg_hba.conf

> host    all             all             127.0.0.1/32            trust

> host    all             all             IP/24                   trust

> host    all             all             IP/32                   trust

nano /var/lib/pgsql/9.6/data/worker/postgresql.conf

> listen_addresses = '*'

> max_connections = 151

# Master

sudo -i -u postgres psql -c "SELECT * from master_add_node('datanode1.xxx', 5432);"

sudo -i -u postgres psql -c "SELECT * from master_add_node('datanode2.xxx', 5432);"

### Show List ?
sudo -i -u postgres psql -c "SELECT * FROM master_get_active_worker_nodes();"

su postgres

bin/initdb -D /var/lib/pgsql/9.6/data/master

echo "shared_preload_libraries = 'citus'" >> /var/lib/pgsql/9.6/data/master/postgresql.conf

bin/pg_ctl -D /var/lib/pgsql/9.6/data/master -o "-p 9700" -l /var/lib/pgsql/9.6/data/master/master_logfile start

bin/psql -p 9700 -c "CREATE EXTENSION citus;"

bin/psql -p 9700 -c "SELECT * from master_add_node('datanode1.xxx', 9701);" 

bin/psql -p 9700 -c "SELECT * from master_add_node('datanode1.xxx', 9701);" 

nano /var/lib/pgsql/9.6/data/master/pg_hba.conf

> host    all             all             127.0.0.1/32            trust

> host    all             all             IP/24                   trust

> host    all             all             IP/32                   trust

nano /var/lib/pgsql/9.6/data/master/postgresql.conf

> listen_addresses = '*'

> max_connections = 151