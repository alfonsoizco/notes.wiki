#### MONITOR IN REAL TIME NUMBER APACHE CONNECTIONS

`netstat -puntal | grep apache2 | awk '{ print  }' | cut -d: -f1 |sort | uniq -c`