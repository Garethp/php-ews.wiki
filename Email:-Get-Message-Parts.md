This example demonstrates how to retrieve the parts of a body.
```php
<?php
$ews = new ExchangeWebServices($host, $username, $password, $version);
$message_id = 'your message id here';

// Build the body request.
$request = new EWSType_GetItemType();
$request->ItemShape = new EWSType_ItemResponseShapeType();
$request->ItemShape->BaseShape = EWSType_DefaultShapeNamesType::ALL_PROPERTIES;
// You can get the body as HTML, text or "best".
$request->ItemShape->BodyType = EWSType_BodyTypeResponseType::HTML;

// Add the body property.
$body_property = new EWSType_PathToUnindexedFieldType();
$body_property->FieldURI = 'item:Body';
$request->ItemShape->AdditionalProperties = new EWSType_NonEmptyArrayOfPathsToElementType();
$request->ItemShape->AdditionalProperties->FieldURI = array($body_property);

$request->ItemIds = new EWSType_NonEmptyArrayOfBaseItemIdsType();
$request->ItemIds->ItemId = array();

// Add the message to the request.
$message_item = new EWSType_ItemIdType();
$message_item->Id = $message_id;
$request->ItemIds->ItemId[] = $message_item;

$response = $ews->GetItem($request);
var_dump($response);
```

You could retrieve the parts for multiple messages by adding a `ItemIdType` for each for each to `$request->ItemIds->ItemId`. In the example below, assume that `$messages_response` is the result of a `FindItem` request for messages. See the [Email: Get List](https://github.com/jamesiarmes/php-ews/wiki/Email:-Get-List) wiki page for more information on retrieving a list of email messages.
```php
<?php
// Build the body request.
$body_request = new EWSType_GetItemType();
$body_request->ItemShape = new EWSType_ItemResponseShapeType();
$body_request->ItemShape->BaseShape = EWSType_DefaultShapeNamesType::ALL_PROPERTIES;
// You can get the body as HTML, text or "best".
$body_request->ItemShape->BodyType = EWSType_BodyTypeResponseType::HTML;

// Add the body property.
$body_property = new EWSType_PathToUnindexedFieldType();
$body_property->FieldURI = 'item:Body';
$body_request->ItemShape->AdditionalProperties = new EWSType_NonEmptyArrayOfPathsToElementType();
$body_request->ItemShape->AdditionalProperties->FieldURI = array($body_property);

$body_request->ItemIds = new EWSType_NonEmptyArrayOfBaseItemIdsType();
$body_request->ItemIds->ItemId = array();

// Iterate over the messages and add each to the body request.
$messages = $messages_response->ResponseMessages->FindItemResponseMessage->RootFolder->Items->Message;
foreach ($messages as $message) {
  // Add the message to the request.
  $message_item = new EWSType_ItemIdType();
  $message_item->Id = $message->ItemId->Id;
  $body_request->ItemIds->ItemId[] = $message_item;
}

$body_response = $ews->GetItem($body_request);
var_dump($body_response);
```