# Changelog

## 1.2.0

- changed package `AmazonSqs.v2012_11_05`

Jadpo 0.7 asks a provider package to say, for every field it sends, whether
the field can hold personal data. The queue's address, a message's receipt
handle and the number of messages to take are labelled as never holding any.
What is sent hasn't changed. The labels need Jadpo 0.7.

## 1.1.0

- changed package `AmazonSqs.v2012_11_05`

Checked against Amazon SQS's documentation for receiving and deleting a
message, and marked as reviewed. Nothing an app writes changes.

## 1.0.0

- first release

Reads an SQS queue through the `receiving` capability: each message becomes
the app's event, and is deleted once that event is kept.
