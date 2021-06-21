#### Supported storage types
SafeChat supports many different Database softwares for storage. \
The supported database softwares are the following:
| Name | Config value|
| --- | --- |
| H2 | `h2` |
| MySQL | `mysql` |
| MariaDB | `mariadb` |
| IBM DB2 | `db2` |
| HyperSQL | `hsql` |
| PostgreSQL | `postgresql` |
| CockroachDB | `cockroachdb` |
| Microsoft SQLServer | `sqlserver` |

The storage feature will use java persistence to save flags, warning, and other data. \
In order to use a specific type of database software, you must first configure the [database-settings.toml](https://github.com/Jochyoua/SafeChatX/blob/master/safechat/src/main/resources/database-settings.toml).

#### database-settings.yml
| Path | Accepted values |
| --- | --- |
| sql-flavor | `h2`, `mysql`, `mariadb`, `db2`, `hsql`, `postgresql`, `cockroachdb`, `sqlserver` |
| username | `SQL Account username` *only for SQL flavors that require authentication* |
| password | `SQL Account password` *only for SQL flavors that require authentication* |
| db-name | `Database name` *only for SQL flavors that require databases* |
| port | `3306` *The port used to connect to your database* |
| address | `localhost` *The host used to connect to your database, non-file types only* |
| timeout | `1500` *The amount of time in milliseconds before giving up for unresponsiveness* |
| filepath | `./plugins/SafeChat/safechat` *Location to store database files in file-based SQL flavors* |