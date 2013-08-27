	Public function replyToMessage($id,$changeKey)
	{
		$ews = new ExchangeWebServices(url, username, password, ExchangeWebServices::VERSION_2010_SP1);

		//$msg = new EWSType_ReplyAllToItemType();
		$msg = new EWSType_MessageType();
		
		// In Case you need to Add a CC
		$cc = new EWSType_ArrayOfRecipientsType();
		$cc->Mailbox = new EWSType_EmailAddressType();
		$cc->Mailbox->EmailAddress = 'example@example.com';
		$cc->Mailbox->Name = 'DisplayName';
		
		$msg->CcRecipients = $cc;
		
		$msg->ReferenceItemId = new EWSType_ItemIdType();
		$msg->ReferenceItemId->Id = $id;
		$msg->ReferenceItemId->ChangeKey = $changeKey;

		$msg->NewBodyContent = new EWSType_BodyType();
		$msg->NewBodyContent->BodyType = 'HTML';
		$msg->NewBodyContent->_ = 'HTML Content Here';

		$msgRequest = new EWSType_CreateItemType();
		$msgRequest->Items = new EWSType_NonEmptyArrayOfAllItemsType();
		$msgRequest->Items->ReplyAllToItem = $msg;
		$msgRequest->MessageDisposition = 'SendAndSaveCopy';
		$msgRequest->MessageDispositionSpecified = TRUE;
		
		$response = $ews->CreateItem($msgRequest);
		
		return $response->ResponseMessages->CreateItemResponseMessage->ResponseCode;

	}

**Before using this, we need to edit the EWSType/MessageType.php**.
Add the below line at the end of the class just before the Class closing Tag:

```public $NewBodyContent;```