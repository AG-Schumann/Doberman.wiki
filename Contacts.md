# Contacts and Alarm/Warning handling

## Contacts
Info about contacts is stored in the database under `settings/contacts`. Each contact has the following information:

    {
        'name' : <contact name>,
        'sms' : <contact sms>,
        'email' : <contact email>,
        'status' : ('ON')|('SMS')|('MAIL')|('OFF')
    }

Most fields are self-explanatory. The `status` field is how each contact receives messages. `OFF` means they receive no messages, `MAIL` is email only, `SMS` is SMS only, `ON` means they will receive both SMS and email messages.

## Alarms and Warnings

The Doberman main executable monitors the database for alarms logged by the controllers. Controllers log alarms with a max frequency at most the value specified in the controller's config doc. Doberman pulls all unacknowledged alarms/warnings from the database, collates them into a single message, and then sends it to any contacts with the correct status. Warnings are only sent via email, alarms are send by both SMS and email. Information about the server connection information (for sending messages) is stored in the `contacts` collection in a document with the field `conn_details`. Messages are sent with a max frequency set by the current operational mode.