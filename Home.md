Welcome to the fastapi-ifttt-integration wiki!

## Table Created
```sql
CREATE TABLE remainder_ifttt (
    message_date TIMESTAMP PRIMARY KEY, -- Using Timestamp is best for comparison
    message TEXT
);
```

## Insert test data

```sql
INSERT INTO remainder_ifttt (message_date, message) VALUES ('2026-02-09 12:30:00', 'check ITRS monitoring');
INSERT INTO remainder_ifttt (message_date, message) VALUES ('2026-02-09 13:45:00', 'Go for lunch');
INSERT INTO remainder_ifttt (message_date, message) VALUES ('2026-02-09 13:00:00', 'Take coffee');
INSERT INTO remainder_ifttt (message_date, message) VALUES ('2026-02-09 11:30:00', 'Buy wireless remote');
```

## Create a postgresql function

Need to go through: https://gist.github.com/hemanth22/bf6115d7452b012bc0383ba0b44b8fb8