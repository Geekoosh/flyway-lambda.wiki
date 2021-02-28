flyway-lambda logs to `CloudWatch`.
For troubleshooting, look for a multi-line dump of configuration starting with: `Flyway configuration:`

Lambda also dumps the migration files according to the configuration to log.
For troubleshooting, look for a comma-separated list of file paths starting with: `Migration files:`