# Test Cases for Calendar page

## Verify environmental variable

```bash
echo "[TASK 1] Verify POSTGRES DB HOSTNAME"
echo $postgres_host
echo "[TASK 2] Verify POSTGRES DB NAME"
echo $postgres_db
echo "[TASK 3] Verify POSTGRES DB PORT"
echo $postgres_port
echo "[TASK 4] Verify POSTGRES DB USER"
echo $postgres_user
echo "[TASK 5] Verify POSTGRES DB PASSWORD"
echo $postgres_password
echo "[TASK 6] Verify MONGODB CONNECTION STRING"
echo $MONGODB_CLOUD
```

```shell
chmod 755 verifyenv_local.sh && ./verifyenv_local.sh
```


## MongoDB Connection

```python
from pymongo.mongo_client import MongoClient
from pymongo.server_api import ServerApi
import os

uri = os.environ.get("MONGODB_CLOUD")

# Create a new client and connect to the server
client = MongoClient(uri, server_api=ServerApi('1'))

# Send a ping to confirm a successful connection
try:
    client.admin.command('ping')
    print("Pinged your deployment. You successfully connected to MongoDB!")
except Exception as e:
    print(e)
```

## MongoDB Update values

```python
import os
import psycopg2
import logging
import sys
import json
from datetime import datetime
import pytz
from pymongo.mongo_client import MongoClient
from pymongo.server_api import ServerApi

# Configure logging
logger = logging.getLogger(__name__)

# Environment variables
POSTGRES_HOST = os.environ.get('postgres_host')
POSTGRES_DB = os.environ.get('postgres_db')
POSTGRES_PORT = os.environ.get('postgres_port')
POSTGRES_USER = os.environ.get('postgres_user')
POSTGRES_PASSWORD = os.environ.get('postgres_password')

def get_db_connection_for_calender():
    try:
        connection = psycopg2.connect(
            host=POSTGRES_HOST,
            database=POSTGRES_DB,
            user=POSTGRES_USER,
            password=POSTGRES_PASSWORD,
            port=POSTGRES_PORT
        )
        return connection
    except psycopg2.Error as e:
        logger.error(f"Error connecting to PostgreSQL: {e}")
        return None

def get_postgres_data_for_calender():
    """
    Connects to PostgreSQL and fetches reminders for the current date.
    Returns a list of dictionaries or None if error/no data.
    """
    connection = get_db_connection_for_calender()
    if not connection:
        logger.error("Database connection failed during processing.")
        return None

    logger.info("Database connection successful.")
    
    # Timezone setup
    try:
        ist_timezone = pytz.timezone("Asia/Kolkata")
        logger.info(f"Timezone set to IST: {ist_timezone}")
        current_dt = datetime.now(ist_timezone)
        logger.info(f"Current date and time: {current_dt}")
        formatted_date = current_dt.strftime("%Y-%m-%d")
        logger.info(f"Processing for date: {formatted_date}")
    except Exception as e:
        logger.error(f"Timezone error: {str(e)}")
        connection.close()
        return None

    cursor = connection.cursor()
    query = """
    SELECT json_agg(t) FROM (
        SELECT
            message_date,
            message
        FROM
            remainder_ifttt
        ORDER BY
            message_date
    ) t;
    """

    try:
        logger.info(f"Executing query for date: {formatted_date}")
        cursor.execute(query, (formatted_date,))
        row = cursor.fetchone()
        
        if row and row[0]:
            messages = row[0]
            logger.info(f"Fetched {len(messages)} messages from DB.")
            return messages
        else:
            logger.info("No messages found for today.")
            return []

    except Exception as e:
        logger.error(f"Error during processing: {e}")
        return None
    finally:
        cursor.close()
        connection.close()

def mongodb_fetch_calender_data():
    mongodb_uri = os.environ.get("MONGODB_CLOUD")
    if not mongodb_uri:
        logger.info("Error: MONGODB_CLOUD environment variable not set.")
        return

    # Create a new client and connect to the server
    client = MongoClient(mongodb_uri, server_api=ServerApi('1'))

    try:
        # Send a ping to confirm a successful connection
        client.admin.command('ping')
        logger.info("Successfully connected to MongoDB!\n")

        ## Specify your database and collection names here
        db = client["calenderly"]
        collection = db["reminders_cache"]
        
        # Example query using placeholder names
        documents = collection.find({})
        for doc in documents:
            print(doc)

    except Exception as e:
        print(f"An error occurred: {e}")
    finally:
        client.close()

def update_mongodb_data(data):
    """
    Mongodb: Update mongoDB cache with json data stored in postgres
    """
    try:
        # Import the mongo client initialized in mongodb.py
        from mongodb import client
        
        # Connect to your preferred database and collection
        db = client['calenderly']
        collection = db['reminders_cache']
        
        # Clear the old cache
        collection.delete_many({})
        
        # Insert the new data
        if data:
            if isinstance(data, list):
                collection.insert_many(data)
            elif isinstance(data, dict):
                collection.insert_one(data)
            else:
                logger.warning("Data format not recognized. Expected list or dict.")
                
        logger.info("Successfully updated MongoDB cache with PostgreSQL data.")
        
    except Exception as e:
        logger.error(f"Error updating MongoDB: {e}")

if __name__ == "__main__":
    logging.basicConfig(level=logging.DEBUG, format='%(asctime)s - %(levelname)s - %(message)s')
    data = get_postgres_data_for_calender()
    if data is not None:
        update_mongodb_data(data)
        mongodb_fetch_calender_data()
    else:
        logger.error("Failed to fetch data from PostgreSQL.")
        sys.exit(1)

```

## MongoDB fetch values
```python
import os
from pymongo.mongo_client import MongoClient
from pymongo.server_api import ServerApi

def mongodb_fetch_calender_data():
    uri = os.environ.get("MONGODB_CLOUD")
    if not uri:
        print("Error: MONGODB_CLOUD environment variable not set.")
        return

    # Create a new client and connect to the server
    client = MongoClient(uri, server_api=ServerApi('1'))

    try:
        # Send a ping to confirm a successful connection
        client.admin.command('ping')
        print("Successfully connected to MongoDB!\n")

        ## Specify your database and collection names here
        db = client["calenderly"]
        collection = db["reminders_cache"]
        
        # Example query using placeholder names
        documents = collection.find({})
        for doc in documents:
            print(doc)

    except Exception as e:
        print(f"An error occurred: {e}")
    finally:
        client.close()

if __name__ == "__main__":
    mongodb_fetch_calender_data()

```

## MongoDB Calendar Generation

```python
import os
import json
from datetime import datetime
from jinja2 import Template
from pymongo.mongo_client import MongoClient
from pymongo.server_api import ServerApi

def mongodb_fetch_calender_data():
    uri = os.environ.get("MONGODB_CLOUD")
    if not uri:
        print("Error: MONGODB_CLOUD environment variable not set.")
        return []

    # Create a new client and connect to the server
    client = MongoClient(uri, server_api=ServerApi('1'))

    try:
        # Send a ping to confirm a successful connection
        client.admin.command('ping')
        print("Successfully connected to MongoDB!\n")

        ## Specify your database and collection names here
        db = client["calenderly"]
        collection = db["reminders_cache"]
        
        # Example query using placeholder names
        documents = list(collection.find({}))
        return documents

    except Exception as e:
        print(f"An error occurred: {e}")
        return []
    finally:
        client.close()

def generate_calendar_html(data):
    events = []
    seen_events = set()

    for item in data:
        date_str = item.get('message_date')
        if not date_str: continue
        
        # Format the date into ISO8601 for FullCalendar
        if isinstance(date_str, datetime):
            date_iso = date_str.isoformat()
        else:
            # Assumes format like '2026-02-12T01:42:00' or '2026-02-12 01:42:00'
            date_iso = str(date_str).replace(' ', 'T')

        title = str(item.get('message', 'Reminder'))
        day_key = date_iso.split('T')[0]
        msg_key = title.strip().lower()

        is_duplicate = (day_key, msg_key) in seen_events
        seen_events.add((day_key, msg_key))

        event_data = {
            'title': title,
            'start': date_iso
        }

        if is_duplicate:
            event_data['className'] = 'duplicate-event'

        events.append(event_data)

    events_json = json.dumps(events)

    template_str = """
    <!DOCTYPE html>
    <html lang='en'>
    <head>
        <meta charset='utf-8' />
        <title>Interactive Calendar View</title>
        <!-- FullCalendar CDN -->
        <script src='https://cdn.jsdelivr.net/npm/fullcalendar@6.1.11/index.global.min.js'></script>
        <style>
            body {
                margin: 40px 10px;
                padding: 0;
                font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
                background-color: #f0f2f5;
                color: #333;
            }
            #calendar-container {
                background-color: #ffffff;
                padding: 25px;
                border-radius: 10px;
                box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
                max-width: 1200px;
                margin: 0 auto;
            }
            
            /* Minimalist styling tweaks for Google/Outlook look */
            .fc-toolbar-title {
                font-size: 1.5em !important;
                font-weight: 600;
                color: #1a73e8;
            }
            .fc .fc-button-primary {
                background-color: #1a73e8 !important;
                border-color: #1a73e8 !important;
            }
            .fc .fc-button-primary:not(:disabled):active,
            .fc .fc-button-primary:not(:disabled).fc-button-active {
                background-color: #1557b0 !important;
                border-color: #1557b0 !important;
            }
            .fc-event {
                cursor: pointer;
                border-radius: 4px;
                box-shadow: 0 1px 2px rgba(0,0,0,0.1);
                padding: 2px;
            }
            .duplicate-event, .duplicate-event .fc-event-main {
                background-color: transparent !important;
                border-color: transparent !important;
                box-shadow: none !important;
                color: #888888 !important;
                font-weight: normal !important;
            }
        </style>
        <script>
            document.addEventListener('DOMContentLoaded', function() {
                var calendarEl = document.getElementById('calendar');
                var eventsData = {{ events_json | safe }};

                var calendar = new FullCalendar.Calendar(calendarEl, {
                    initialView: 'dayGridMonth',
                    headerToolbar: {
                        left: 'prev,next today',
                        center: 'title',
                        right: 'dayGridMonth,timeGridWeek,timeGridDay,listWeek'
                    },
                    events: eventsData,
                    navLinks: true, // can click day/week names to navigate views
                    editable: false,
                    dayMaxEvents: true, // allow "more" link when too many events
                    eventTimeFormat: { // like '14:30'
                        hour: '2-digit',
                        minute: '2-digit',
                        meridiem: false
                    }
                });

                calendar.render();
            });
        </script>
    </head>
    <body>
        <div id='calendar-container'>
            <div id='calendar'></div>
        </div>
    </body>
    </html>
    """
    
    template = Template(template_str)
    html_output = template.render(events_json=events_json)
    
    with open('calendar.html', 'w') as f:
        f.write(html_output)
    print("Google/Outlook Calendar view generated and saved to `calendar.html`!")

if __name__ == "__main__":
    data = mongodb_fetch_calender_data()
    if data:
        generate_calendar_html(data)
    else:
        print("No data fetched. Calendar creation skipped.")

```