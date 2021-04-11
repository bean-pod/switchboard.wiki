# Switchboard System Tests
The following features are tested with automated system tests.
1. Log in
2. Create an encoder device
3. View a device's logs
4. Create a decoder device
5. Create a stream between two devices
6. View a stream's logs
7. Delete a stream
8. Rename a device
9. Create a new user
10. User's can only view devices they own

## Log in
Test steps:

## Create an encoder device
Test steps:
1. Create a new device through the service API
2. Create new encoder through the service API
3. Open the device table page
4. Assert that the encoder appears in the table
![Add encoder GIF](https://github.com/bean-pod/switchboard/blob/master/docs/assets/systemtests/add_encoder.gif)

## View a device's logs
Test steps:

## Create a decoder device
Test steps:
1. Create a new device through the service API
2. Create new decoder through the service API
3. Open the device table page
4. Click the receiver tab
4. Assert that the decoder appears in the table
![Add decoder GIF](https://github.com/bean-pod/switchboard/blob/master/docs/assets/systemtests/add_decoder.gif)

## Create a stream between two devices
Test steps:
1. Open the streams creation page
2. Select the created sender
3. Choose port 8080 from the dropdown
4. Select the created receiver
5. Choose port 8080 from the dropdown
6. Click the stream button
7. Refresh the page
8. Assert that the stream appears in the list
![Create stream GIF](https://github.com/bean-pod/switchboard/blob/master/docs/assets/systemtests/create_stream.gif)

## View a stream's logs
Test steps:

## Delete a stream
Test steps:
1. Open the stream creation page
2. Press the delete button in the streams list
3. Refresh the page
4. Assert that the stream does not appear in the list
![Delete stream GIF](https://github.com/bean-pod/switchboard/blob/master/docs/assets/systemtests/delete_stream.gif)

## Rename a device
Test steps:

## Create a new user
Test steps:

## User's can only view devices they own
Test steps:
