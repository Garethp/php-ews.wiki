This example shows how to update an existing event.
```php
<?php
// Define the event to be updated.
$event_id = '<existing event id>';
$event_change_key = '<existing event change key>';

$ews = new ExchangeWebServices($host, $username, $password, $version);

$request = new EWSType_UpdateItemType();
$request->ConflictResolution = 'AlwaysOverwrite';
$request->SendMeetingInvitationsOrCancellations = 'SendOnlyToAll';
$request->ItemChanges = array();

$change = new EWSType_ItemChangeType();
$change->ItemId = new EWSType_ItemIdType();
$change->ItemId->Id = $event_id;
$change->ItemId->ChangeKey = $event_change_key;

//Update Subject Property
$field = new EWSType_SetItemFieldType();
$field->FieldURI = new EWSType_PathToUnindexedFieldType();
$field->FieldURI->FieldURI = 'item:Subject';
$field->CalendarItem = new EWSType_CalendarItemType();
$field->CalendarItem->Subject = 'New Subject';
$change->Updates->SetItemField[] = $field;

//Update Start Property
$field = new EWSType_SetItemFieldType();
$field->FieldURI = new EWSType_PathToUnindexedFieldType();
$field->FieldURI->FieldURI = 'calendar:Start';
$field->CalendarItem = new EWSType_CalendarItemType();
$field->CalendarItem->Start = '2013-09-12T05:00:00+00:00';
$change->Updates->SetItemField[] = $field;

$request->ItemChanges[] = $change;

$response = $ews->UpdateItem($request);
var_dump($response);
```