# Hosting the Proton Mail connection

These are maintenance files for an owner-operated mail connector. The [project overview](../README.md) explains what it lets an assistant do and how sending is approved.

This is not a one-click email service. The scripts were written for a particular server arrangement. They can change server users, installed software, network rules and running services. Someone setting up another installation should read and adapt them before running anything.

## How the parts fit together

Proton Mail Bridge makes the owner's mail available to the connector. The two run under separate, limited server accounts. Mail connections stay inside the server; the assistant reaches the connector through an encrypted web connection and an owner-restricted sign-in.

Passwords and other private settings are stored outside this repository. Bridge decrypts mail on the server, and content retrieved for the assistant is shared with that assistant. Hosting the connector therefore requires trusting and maintaining that server.

Backup checks can establish that saved data restores correctly. They do not, by themselves, establish that a replacement server can take over a live mail connection.

## Setup, releases and recovery

The [technical reference](TECHNICAL.md) contains the server layout, setup instructions, release checks and rollback procedures. Keep those checks separate from any dated example results in the notes. A previous successful test does not establish the current server's condition.
