# Contacts and Alarm/Warning handling

## Contacts
Info about contacts is stored in the database under `settings/contacts`. Each contact has the following information:

    {
        'name' : <contact name>,
        'sms' : <contact sms>,
        'email' : <contact email>,
        'status' : <integer>
    }

Most fields are self-explanatory. The `status` field is what level of alarm messages this contact will receive (-1 disables). A higher number means the situation must be worse before this contact is notified. The `sms` field isn't necessary if no alarm levels include distributing messages via sms.

## Alarms and Warnings

The Doberman main executable monitors the database for alarms logged by the controllers. Controllers log alarms with a max frequency at most the value specified in the controller's config doc. Doberman pulls all unacknowledged alarms/warnings from the database, collates them into a single message for each alarm level, and then sends it to any contacts with the corresponding level. Message protocols are stored in the `alarm_config` collection with documents that look like `{"level" : 2, "protocols" : ["email", "sms"]}` (for instance), which indicates that a level 2 alarm causes messages to be issued by both email and sms. If a document for a given alarm level doesn't exist, it uses the next lowest. Information about the server connection information (for sending messages) is stored in the `alarm_config` collection in a document with the field `connection_details`. Messages are sent with a max frequency set by the current operational mode.