## Service Announcements Draft Guidance

### Introduction

The DODP2 provides enhanced functions to enable communication to Users. Service Announcements may be short messages in text and/or audio form to inform Users of events. These could include informing the User about new titles available, overdue notices, or important messages such as server maintenance announcements.

DODP2 is a "Pull" protocol.  Therefore it not recommended for sending time critical messages (such as emergency announcements) as it is dependent on the Reading System to poll the Service and Pull the announcement based on a set "Pull Frequency".

The Service Announcements Operation is optional. A server may wish not to implement the Operation, however its implementation is recommended as it allows efficient communication to Users via Reading Systems that support the Operation. It is a requirement that Reading Systems support this Operation.

 
### Enabling Support for Service Announcements

A Service supporting Announcements must inform the Reading System by including an Operation element with the value of `SERVICE_ANNOUNCEMENTS` in its `serviceAttributes` as a response to `logOn()`.

Equally, a Service can indicate it does not support Announcements by not including the `SERVICE_ANNOUNCEMENTS` value.

If a Service does not support Service Announcements, the Service must return an `operationNotSupported` Fault when a Reading System calls `getServiceAnnouncements()`.

#### Example: Service Attributes for a Service supporting Service Announcements

```xml
<serviceAttributes xmlns="http://www.daisy.org/ns/daisy-online/">
  <serviceProvider id="gy-zenith" />
  <service id="gy-zenith-libraryServiceDeluxe" />
  <supportsServerSideBack>true</supportsServerSideBack>
  <supportsSearch>true</supportsSearch>
  <supportedUplinkAudioCodecs>
    <codec>audio/mpeg</codec>
  </supportedUplinkAudioCodecs>
  <supportsAudioLabels>true</supportsAudioLabels>
  <supportedOptionalOperations>
    <operation>DYNAMIC_MENUS</operation>
    <operation>SET_BOOKMARKS</operation>
    <operation>GET_BOOKMARKS</operation>
    <operation>SERVICE_ANNOUNCEMENTS</operation>
    <operation>PDTB2_KEY_PROVISION</operation>
  </supportedOptionalOperations>
  <accessConfig>STREAM_AND_RESTRICTED_DOWNLOAD</accessConfig>
  <announcementsPullFrequency>120</announcementsPullFrequency>
  <progressStateOperationAllowed>true</progressStateOperationAllowed>
</serviceAttributes>
```
 
### Announcements Pull Frequency

The `announcementPullFrequency` value found in the `serviceAttributes` informs the Reading System how often to pull Announcements from the Service. A Service may choose to enter a value of "0", in which case the Reading System should only pull Announcements after `logOn()`. The value is specified in minutes.

Services should consider the value of the `announcementPullFrequency`. It is recommended not to make this value too frequent unless delivery of urgent messages is of paramount importance as this could lead to performance issues due to constant polling of the server as well as increased data traffic for the User. This is especially relevant for Reading Systems in mobile networks.

#### Example: serviceAttributes for a Service with announcementPullFrequency of 2 hours (120 minutes)

```xml
<serviceAttributes xmlns="http://www.daisy.org/ns/daisy-online/">
  <serviceProvider id="gy-zenith" />
  <service id="gy-zenith-libraryServiceDeluxe" />
  <supportsServerSideBack>true</supportsServerSideBack>
  <supportsSearch>true</supportsSearch>
  <supportedUplinkAudioCodecs>
    <codec>audio/mpeg</codec>
  </supportedUplinkAudioCodecs>
  <supportsAudioLabels>true</supportsAudioLabels>
  <supportedOptionalOperations>
    <operation>DYNAMIC_MENUS</operation>
    <operation>SET_BOOKMARKS</operation>
    <operation>GET_BOOKMARKS</operation>
    <operation>SERVICE_ANNOUNCEMENTS</operation>
    <operation>PDTB2_KEY_PROVISION</operation>
  </supportedOptionalOperations>
  <accessConfig>STREAM_AND_RESTRICTED_DOWNLOAD</accessConfig>
  <announcementsPullFrequency>120</announcementsPullFrequency>
  <progressStateOperationAllowed>true</progressStateOperationAllowed>
</serviceAttributes>
```
 
### Reading System checking Announcements

A Reading System checks for new Announcements when connected to a Service by calling the `getServiceAnnouncements()` Operation.

It is recommended that Reading Systems check for Announcements immediately after completing the initialization of a new Session and re-checks every X minutes according to the `announcmentPullFrequency`.

A Reading System should not call the `getServiceAnnouncements()` Operation if the Service does not have the `SERVICE_ANNOUNCEMENTS` value in its `serviceAttributes`.

#### Example: getServiceAnnouncements SOAP call

```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
  <s:Header>
    <Action s:mustUnderstand="1" xmlns="http://schemas.microsoft.com/ws/2005/05/addressing/none">http://www.daisy.org/ns/daisy-online/IDAISYOnlineService/getServiceAnnouncements</Action>
  </s:Header>
  <s:Body xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <getServiceAnnouncements xmlns="http://www.daisy.org/ns/daisy-online/" />
  </s:Body>
</s:Envelope>
```

### Service Response

If Announcements are not available the Service must respond with an empty Announcement list.

#### Example: Announcement

```xml
<announcements xmlns="http://www.daisy.org/ns/daisy-online/">
  <announcement id="downtime" priority="HIGH" type="SYSTEM">
    <label xml:lang="en">
      <text>The Service will not be available for 30 minutes from 1:30pm today, Friday the 10th of September due to maintenance.</text>
      <audio uri="http://example.com/content/messages/current.mp3" rangeBegin="0" rangeEnd="65856" size="65856"/>
    </label>
  </announcement>
  <announcement id="survey" priority="MEDIUM" type="INFORMATION">
    <label xml:lang="en">
      <text>A new survey is available, fill it in online at our home page, or use your Daisy Online Reading System if it has the required capabilities. Chance to win a Phantom Pocket Reader!</text>
      <audio uri="http://example.com/content/messages/current.mp3" rangeBegin="65857" size="92112"/>
    </label>
  </announcement>
</announcements>
```xml

#### Example: Empty Service Announcement SOAP response

```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
  <s:Header>
    <ActivityId CorrelationId="683a3f7c-6787-4fe3-97b6-72d563635c7a" xmlns="http://schemas.microsoft.com/2004/09/ServiceModel/Diagnostics">922f0811-e889-4422-8a83-83090d7ebe0e</ActivityId>
  </s:Header>
  <s:Body xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <getServiceAnnouncementsResponse xmlns="http://www.daisy.org/ns/daisy-online/">
      <announcements />
    </getServiceAnnouncementsResponse>
  </s:Body>
</s:Envelope>
```
 
### Announcement Attributes

Announcements may contain the following attributes. This document will refer to the example in the previous section to describe the different attributes available.

#### Announcement id

The `id` attribute is required and valid only for the current session. This is the identifier of the Announcement.

A Service may remove unread Announcements from the Service at any time and for any reason. To avoid potential retrieval conflicts, a Reading System must treat the Announcement ids as valid only for the duration of the active Session.
 
#### Announcement Type

The Announcement type indicates the kind of Announcement being sent to the Reading System. Announcement types are optional and have a default value of `INFORMATION`.

The possible Announcement types are:

* `INFORMATION`<br>
Service news, general "non actionable" information this will be the most common type of Announcement for general information, more often this type would have priority values of `LOW` or `MEDIUM`.

* `SYSTEM`<br>
Actionable information for the User, for example account, Service outages or eminent book expiry or overdue, more often this type would have a priority value of `HIGH` or `MEDIUM`. 

#### Announcement Priority

The Announcement priority informs the Reading System of the immediacy with which the Announcement should be rendered. It is a required attribute with a default value of `LOW`.

Following are the possible Announcement priority types as well as examples of how Reading Systems may interpret the Announcement priority to render them to the User:

* `HIGH`<br>
Immediately interrupt all current activities (including audio playback) and automatically render the Announcement to the User.

* `MEDIUM`<br>
Wait until the current activity (e.g. streaming a file) is finished and then automatically render the Announcement to the User.

* `LOW`<br>
Next time the Reading System is idle (e.g. pause mode) it will render the Announcement to the User. 

In all cases a Reading System must present the Announcement in a way that enables the User to re-read the Announcement.

#### Example: XML Fragment containing Announcement id, type and priority

```xml
<announcement id="downtime" priority="HIGH" type="SYSTEM">
```

### Announcements with Audio files

Announcements may contain audio files. Services in countries where TTS doesn’t correctly render their native language are advised to attach such a file.

The use of audio files is optional. When attaching audio Announcements Services should also be mindful of the load on the Service, Reading Systems, as well as bandwidth that particularly affects Users of mobile networks.

The Audio element is used to contain the URI to the audio file as well as the attributes.

#### Example: XML Fragment containing Audio Element

```xml
<announcement id="downtime" priority="HIGH" type="SYSTEM">
  <label xml:lang="en">
    <text>The Service will not be available for 30 minutes from 1:30pm today, Friday the 10th of September due to maintenance.</text>
    <audio uri="http://example.com/content/messages/current.mp3" rangeBegin="0" rangeEnd="65856" size="65856"/>
  </label>
</announcement>
```

### Attributes of the Audio element

The Audio element may contain the following attributes. This document will refer to the example in the previous section to describe the different attributes available.

#### Audio uri

This is the URI of the audio file containing the Announcement the Reading System should render to the User. This attribute is required..

#### Audio rangeBegin

The Audio `rangeBegin` attribute is the byte offset of the start of the audio resource named in the `uri` attribute. If the `rangeBegin` attribute is not present, the start offset is 0. This attribute is optional.
 
#### Audio rangeEnd

The Audio `rangeEnd` attribute is the byte offset of the end of the audio resource named in the `uri` attribute. If the `rangeEnd` attribute is not present, the end is the last byte of the resource. This attribute is optional.
 
#### Audio size

The Audio `size` attribute is the size in bytes of the audio resource named in the `uri` attribute.

### Mark Announcement as read

After rendering Announcements to a User, a Reading System may call the `markAnnouncementsAsRead()` Operation to inform the Service the Announcement has been read and should not be sent again on the next `getServiceAnnouncements()` call.

A Reading System could choose to present the option to the User to mark an Announcement as read via the UI and immediately delete the Announcement from the Reading System. In this case the Reading System should make it clear to the User the Announcement is being deleted.

Equally a Reading System could choose to mark the Announcement as read after it’s rendered and present the User the option to delete it via the UI, if choosing this option the Reading System should be responsible for caching the Announcement.

To prevent conflicts arising from Announcements that have been removed from the Service, a Reading System must only pass identifier values obtained from the last call to `getServiceAnnouncements()` during the active Session to `markAnnouncementsAsRead()`.

A Reading System may mark more than one Announcement as read in the same call to `markAnnouncementsAsRead()`. If an `invalidParameter` Fault is returned, the Reading System must call `markAnnouncementsAsRead()` sequentially for each Announcement to determine which identifier caused the Fault.

The markAnnouncementsAsRead Operation contains the `read` parameter and the `item` element.

The Service response will be a boolean where `true` means the Announcement was successfully marked as read, otherwise the Service must return a Fault. The Service must not return `false`.

The Service must return `true` if the Announcement was previously returned in the current session.

#### Example: Announcement list showing 2 Announcements

```xml
<announcements>
  <announcement id="891" priority="HIGH">
    <label xml:lang="en">
      <text>Test Announcement 1</text>
    </label>
  </announcement>
  <announcement id="892" priority="HIGH">
    <label xml:lang="en">
      <text>Test Announcement 2</text>
    </label>
  </announcement>
</announcements>
```

#### Example: SOAP call to markAnnouncementsAsRead

```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
  <s:Header>
    <Action s:mustUnderstand="1" xmlns="http://schemas.microsoft.com/ws/2005/05/addressing/none">http://www.daisy.org/ns/daisy-online/IDAISYOnlineService/markAnnouncementsAsRead</Action>
  </s:Header>
  <s:Body xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <markAnnouncementsAsRead xmlns="http://www.daisy.org/ns/daisy-online/">
      <read>
        <item>891</item>
      </read>
    </markAnnouncementsAsRead>
  </s:Body>
</s:Envelope>
```

#### Example: Service SOAP Response

```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
  <s:Header>
    <ActivityId CorrelationId="330549e6-c2a3-4347-b21a-5aa02ab34c7b" xmlns="http://schemas.microsoft.com/2004/09/ServiceModel/Diagnostics">2ed3db37-06c3-4b08-85f5-148991ca160c</ActivityId>
  </s:Header>
  <s:Body xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <markAnnouncementsAsReadResponse xmlns="http://www.daisy.org/ns/daisy-online/">
      <markAnnouncementsAsReadResult>true</markAnnouncementsAsReadResult>
    </markAnnouncementsAsReadResponse>
  </s:Body>
</s:Envelope>
```

#### Example: Announcement xml fragment response to getServiceAnnouncements after markAnnouncementsAsRead

```xml
<announcements>
  <announcement id="892" priority="HIGH">
    <label xml:lang="en">
      <text>Test Announcement 2</text>
    </label>
  </announcement>
</announcements>
```

### Fault handling

Under Construction
