## Draft Bookmarks Guidance

### Introduction

The DODP2 provides Operations to support the storage of bookmarks, highlights and last marks (last reading position on the title) on the Service, which allows Users to synchronize these across multiple devices.

Bookmarks, highlights and last marks are contained in an xml fragment referred to as `bookmarkSet`. The bookmarks grammar used in the protocol is defined by the Portable Bookmarks and Highlights section of the DAISY 3, Release 2005 ANSI/NISO Z39.86-2005 specification.

Reading Systems may store bookmark sets in a Service that supports them by the `updateBookmarks()` operation; Reading Systems can retrieve stored bookmarks with the `getBookmarks()` Operation. Services can also predefine bookmarks for the User to access.

The bookmarks Operations are optional. A Service may wish not to implement the Operations, however their implementation is recommended as it allows Users with multiple devices to preserve their bookmark set, enabling them to for example continue reading a book on a different device from the last reading position. It is a requirement that Reading Systems support this Operation.
 
### Enabling Support for Bookmark Operations

A Service may support the retrieval of bookmark sets or both the setting and retrieval of bookmark sets.

A Service supporting setting of bookmark sets must inform the Reading System by including an Operation element with the value of `SET_BOOKMARKS` in its `serviceAttributes` as a response to `logOn()`, a Service supporting the retrieval of bookmark sets must include the `GET_BOOKMARKS` value in its response.

Equally, a Service can indicate it does not support one or both Operations by not including the `SET_BOOKMARKS` and or `GET_BOOKMARKS` values.

If a Service does not support bookmark Operations, the Service must return an `operationNotSupported` Fault when a Reading System calls `getBookmarks()` or `updateBookmarks()`.

#### Example: Service Attributes for a Service supporting both bookmark Operations.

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

### The bookmarkObject

The `bookmarkObject` contains the `bookmarkSet`, in addition is has an optional attribute with the last modified date and time zone, these attribute enables support for multiple devices setting bookmarks.

When a Reading System receives a bookmark set that is older than its internal bookmark set, it should update the Service bookmark set with its internal copy, where a Reading System receiving a newer bookmark set should update its internal bookmark set with the one received from the Service.

The additional information is also important for supporting setting bookmarks in offline mode, for this reason a Reading System should always update and not entirely replace its internal bookmark set with the bookmark set received from the Service.

### The bookmarkSet

The `bookmarkSet` is described in the Portable Bookmarks and Highlights section of the DAISY 3, Release 2005 ANSI/NISO Z39.86-2005 specification.

A `bookmarkSet` may contain one or more bookmarks, highlights and a last mark.

Bookmark sets contain different elements depending on the type of Content Item they refer to, for instance Audio only Items will express a bookmark based on the time offset for the point referenced to a SMIL, while a Text only Item will express it in a character offset. Text and Audio Items will contain both.

#### Example: Bookmark Set containing examples of all types of Bookmarks on an Audio Only Item

```xml
<bookmarkSet xmlns="http://www.daisy.org/z3986/2005/bookmark/">
   <title>
     <text>Gone with the Wind</text>
     <audio src="gwtw_title.mp3" />
   </title>
   <uid>us-rfbd-JT065</uid>
   <lastmark>
     <ncxRef>gwtw.ncx#lvl1_5</ncxRef>
     <URI>gwtw_ch5.smil#para023</URI>
     <timeOffset>03:52.00</timeOffset>
   </lastmark>
   <bookmark>
     <ncxRef>gwtw.ncx#lvl1_1</ncxRef>
     <URI>gwtw_ch1.smil#para008</URI>
     <timeOffset>00:22.00</timeOffset>
   </bookmark>
   <bookmark>
     <ncxRef>gwtw.ncx#lvl1_3</ncxRef>
     <URI>gwtw_ch3.smil#para012</URI>
     <timeOffset>01:28.00</timeOffset>
     <note>
       <text>Atlanta burns.</text>
     </note>
   </bookmark>
   <hilite>
     <hiliteStart>
       <ncxRef>gwtw.ncx#lvl1_4</ncxRef>
       <URI>gwtw_ch4.smil#para001</URI>
       <timeOffset>00:00.00</timeOffset>
     </hiliteStart>
     <hiliteEnd>
       <ncxRef>gwtw.ncx#lvl1_4</ncxRef>
       <URI>gwtw_ch4.smil#para006</URI>
       <timeOffset>04:06.00</timeOffset>
     </hiliteEnd>
   </hilite>
</bookmarkSet>
```
 
#### Example: Bookmark Set containing a lastmark on a Text Only Item

```xml
<bookmarkSet xmlns="http://www.daisy.org/z3986/2005/bookmark/">
   <title>
      <text>Chemistry Today</text>
   </title>
   <uid>uk-rnib-MM499</uid>
   <lastmark>
      <ncxRef>chemtd.ncx#lvl1_3</ncxRef>
      <URI>chemtd.smil#para297</URI>
      <charOffset>130</charOffset>
   </lastmark>
</bookmarkSet>
```

#### Example: Bookmark Set containing a lastmark on a Text and Audio Item

```xml
<bookmarkSet  xmlns="http://www.daisy.org/z3986/2005/bookmark/">
   <title>
      <text>Physics Yesterday</text>
   </title>
   <uid>uk-rnib-MM498</uid>
   <lastmark>
     <ncxRef>physyd.ncx#lvl1_5</ncxRef>
     <URI>physyd.smil#para_573</URI>
     <timeOffset>02:01.00</timeOffset>
     <charOffset>250</charOffset>
   </lastmark>
</bookmarkSet>
```

### Bookmark Set Elements

A `bookmarkSet` may contain the following elements. This document will refer to the example in the previous section to describe the different elements available.


#### title

Contains the title, in text and in an optional audio clip, of the Content Item for which the bookmark set was created.

##### Example: XML Fragment containing title

```xml
<title>
  <text>Gone with the Wind</text>
  <audio src="gwtw_title.mp3" />
</title>
```
 
#### text

Text of the Title

##### Example: XML Fragment containing title text

```xml
<title>
  <text>Gone with the Wind</text>
  <audio src="gwtw_title.mp3" />
</title>
```

#### audio

The audio clip for title of the Content Item, specified in any format supported.

##### Attributes:

`src` (%URI, #REQUIRED): The src attribute holds the URI of the audio file that contains the referenced clip.

`clipBegin` (%SMILtimeVal, IMPLIED): The clipBegin attribute specifies the beginning of a segment of a continuous media object as a time offset from the start of the media object. The value syntax is defined by the SMIL 2.0 Timing and Synchronization Module [SMIL].

`clipEnd` (%SMILtimeVal, IMPLIED): The clipEnd attribute specifies the end of a segment of a continuous media object as a time offset from the start of the media object. It uses the same attribute value syntax as clipBegin.

##### Example: XML Fragment containing audio text

```xml
<title>
  <text>Gone with the Wind</text>
  <audio src="gwtw_title.mp3" />
</title>
```

#### uid

The globally unique identifier for the book, drawn from the package file. Matches the `dc:Identifier` referenced by the `unique-identifier` attribute on the package file's package element.

##### Example: XML Fragment containing title uid

```xml
<uid>us-rfbd-JT065</uid>
```

#### lastmark

Location where User most recently ceased reading and where player will resume play when restarted. Location consists of a URI pointing to the id attribute of the `par` or `seq` element in the SMIL file that contains the lastmark, plus a time offset and/or character offset to the exact point.

##### Example: XML Fragment containing title lastmark

```xml
<lastmark>
  <ncxRef>gwtw.ncx#lvl1_5</ncxRef>
  <URI>gwtw_ch5.smil#para023</URI>
  <timeOffset>03:52.00</timeOffset>
</lastmark>
```

#### ncxRef

Captures current location in NCX (the id of the current navPoint) at time lastmark, bookmark, or highlight is set. Ensures that current location in NCX and SMIL are synchronized after moving to a lastmark, bookmark, or highlight so that any global navigation commands issued by the User will start from the current location.

##### Example: XML Fragment containing the ncxRef

```xml
<lastmark>
  <ncxRef>gwtw.ncx#lvl1_5</ncxRef>
  <URI>gwtw_ch5.smil#para023</URI>
  <timeOffset>03:52.00</timeOffset>
</lastmark>
```

#### URI

Pointer to id of `par` or `seq` in SMIL that contains the `lastmark`, `bookmark`, `hiliteStart`, or `hiliteEnd`.

##### Example: XML Fragment containing the URI

```xml
<lastmark>
  <ncxRef>gwtw.ncx#lvl1_5</ncxRef>
  <URI>gwtw_ch5.smil#para023</URI>
  <timeOffset>03:52.00</timeOffset>
</lastmark>
```

#### timeOffset

Exact position of `lastmark`, `bookmark`, `hiliteStart`, or `hiliteEnd` in the sequential audio presentation; a non-negative clock value, relative to the start of the SMIL time container referenced in the URI.

##### Example: XML Fragment containing the time offset

```xml
<lastmark>
  <ncxRef>gwtw.ncx#lvl1_5</ncxRef>
  <URI>gwtw_ch5.smil#para023</URI>
  <timeOffset>03:52.00</timeOffset>
</lastmark>
```

#### charOffset

Exact position of `bookmark`, `lastmark`, `hiliteStart`, or `hiliteEnd` in textual content file referenced (via SMIL) by the URI.

##### Example: XML Fragment containing the char offset

```xml
<lastmark>
   <ncxRef>chemtd.ncx#lvl1_3</ncxRef>
   <URI>chemtd.smil#para297</URI>
   <charOffset>130</charOffset>
</lastmark>
```

#### bookmark

Point in document marked by User for direct access in future. Bookmark consists of location and optional note. Location consists of a URI pointing to the id attribute of the `par` or `seq` element in the SMIL file that contains the bookmark, plus a time offset and/or character offset to the exact point.

##### Attributes:

`label` (CDATA, #IMPLIED): optional attribute for use in storing identifying label to assist User in choosing among a set of bookmarks.

`xml:lang` (%languagecode, #IMPLIED): optional attribute for use in identifying the language of label and note for this bookmark, using an [RFC 3066] language code.

##### Example: XML Fragment containing a Bookmark

```xml
<bookmark>
  <ncxRef>gwtw.ncx#lvl1_1</ncxRef>
  <URI>gwtw_ch1.smil#para008</URI>
  <timeOffset>00:22.00</timeOffset>
</bookmark>
```

#### hilite

A block of text marked by the User with an optional note attached.

##### Attributes:

`label` (CDATA, #IMPLIED): optional attribute for use in storing identifying label to assist User in choosing among a set of highlights.

##### Example: XML Fragment containing a Highlight

```xml
<hilite>
  <hiliteStart>
    <ncxRef>gwtw.ncx#lvl1_4</ncxRef>
    <URI>gwtw_ch4.smil#para001</URI>
    <timeOffset>00:00.00</timeOffset>
  </hiliteStart>
  <hiliteEnd>
    <ncxRef>gwtw.ncx#lvl1_4</ncxRef>
    <URI>gwtw_ch4.smil#para006</URI>
    <timeOffset>04:06.00</timeOffset>
  </hiliteEnd>
</hilite>
```

#### hiliteStart

The starting point of highlighted block. Location consists of a URI pointing to the id attribute of the `par` or `seq` element in the SMIL file that contains the beginning of the highlighted section, plus a time offset and/or character offset to the exact point.

##### Example: XML Fragment containing a Highlight Start

```xml
<hilite>
  <hiliteStart>
    <ncxRef>gwtw.ncx#lvl1_4</ncxRef>
    <URI>gwtw_ch4.smil#para001</URI>
    <timeOffset>00:00.00</timeOffset>
  </hiliteStart>
  <hiliteEnd>
    <ncxRef>gwtw.ncx#lvl1_4</ncxRef>
    <URI>gwtw_ch4.smil#para006</URI>
    <timeOffset>04:06.00</timeOffset>
  </hiliteEnd>
</hilite>
```

#### hiliteEnd

End of highlighted block. Location consists of a URI pointing to the id attribute of the `par` or `seq` element in the SMIL file that contains the end of the highlighted section, plus a time offset and/or character offset to the exact point.

##### Example: XML Fragment containing a Highlight End

```xml
<hilite>
  <hiliteStart>
    <ncxRef>gwtw.ncx#lvl1_4</ncxRef>
    <URI>gwtw_ch4.smil#para001</URI>
    <timeOffset>00:00.00</timeOffset>
  </hiliteStart>
  <hiliteEnd>
    <ncxRef>gwtw.ncx#lvl1_4</ncxRef>
    <URI>gwtw_ch4.smil#para006</URI>
    <timeOffset>04:06.00</timeOffset>
  </hiliteEnd>
</hilite>
```

### Reading System calling on getBookmarks

A Reading System can retrieve a bookmark set using the `getBookmarks()` Operation.

The actions that can be performed by `getBookmarks()` are:

* `LASTMARK`<br>
Retrieves the lastmark only.

* `HILITE`<br>
Retrieves all hilites only.

* `BOOKMARK`<br>
Retrieves all bookmarks only.

* `ALL`<br>
Retrieves all bookmarks including those of type lastmark, hilite and bookmark. 

#### Example: SOAP call getBookmarks

```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
  <s:Header>
    <Action s:mustUnderstand="1" xmlns="http://schemas.microsoft.com/ws/2005/05/addressing/none">http://www.daisy.org/ns/daisy-online/IDAISYOnlineService/getBookmarks</Action>
  </s:Header>
  <s:Body xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <getBookmarks xmlns="http://www.daisy.org/ns/daisy-online/">
      <contentID>49219</contentID>
      <action>ALL</action>
    </getBookmarks>
  </s:Body>
</s:Envelope>
```

### Service Response to getBookmarks

The Service will return a `bookmarkSet`.

#### Example: SOAP Response to getBookmarks call

```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
  <s:Header>
    <ActivityId CorrelationId="4920da1a-07ee-4d8b-a5c1-1a6c71bc6935" xmlns="http://schemas.microsoft.com/2004/09/ServiceModel/Diagnostics">a77bc6a6-b095-4e98-8a06-3722f060c989</ActivityId>
  </s:Header>
  <s:Body xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <getBookmarksResponse xmlns="http://www.daisy.org/ns/daisy-online/">
      <bookmarkObject>
        <bookmarkSet xmlns="http://www.daisy.org/z3986/2005/bookmark/">
          <title>
            <text>Bookmark List</text>
          </title>
          <hilite>
            <hiliteStart>
              <ncxRef>TestNCX</ncxRef>
              <URI>TestURI</URI>
              <timeOffset>1.x.10</timeOffset>
            </hiliteStart>
            <hiliteEnd>
              <ncxRef>TestNCX</ncxRef>
              <URI>TestURI</URI>
              <timeOffset>1.x.20</timeOffset>
            </hiliteEnd>
            <note />
          </hilite>
          <bookmark>
            <ncxRef>TestNCX</ncxRef>
            <URI>TestURI</URI>
            <timeOffset>1.x.10</timeOffset>
            <note />
          </bookmark>
        </bookmarkSet>
      </bookmarkObject>
    </getBookmarksResponse>
  </s:Body>
</s:Envelope>
```

### Reading System Setting a Bookmark Object

A Reading System can set, update or delete elements of a bookmark set using the `updateBookmarks()` Operation.

The actions that can be performed by `updateBookmarks()` are:

* `REPLACE_ALL`<br>
Service entirely replaces the User’s bookmarks for this Content item with this new bookmarkObject.

* `ADD`<br>
The Service adds the elements in this bookmarkObject to the User’s bookmarks for this Content item. Any duplicate bookmarks are updated.

* `REMOVE`<br>
The Service removes the elements in this bookmarkObject from the User’s bookmarks for this Content item. 

A Reading System should only use `REPLACE_ALL` when the internal Bookmark Set has recently been updated to ensure it does not miss potential updates to the bookmark set made by other Reading Systems on the same Content Item.

The `REMOVE` function can be used to remove individual marks without having to pass the entire bookmark set; typically this would be used when the User manually removes a bookmark from the active Content Item.

#### Example: updateBookmarks SOAP call REPLACE_ALL

```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
  <s:Header>
    <Action s:mustUnderstand="1" xmlns="http://schemas.microsoft.com/ws/2005/05/addressing/none">http://www.daisy.org/ns/daisy-online/IDAISYOnlineService/updateBookmarks</Action>
  </s:Header>
  <s:Body xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <updateBookmarks xmlns="http://www.daisy.org/ns/daisy-online/">
      <contentID>49219</contentID>
      <action>REPLACE_ALL</action>
      <bookmarkObject>
        <bookmarkSet xmlns="http://www.daisy.org/z3986/2005/bookmark/">
          <title>
            <text>Sample Bookmark Set</text>
          </title>
          <lastmark>
            <ncxRef>TestNCX</ncxRef>
            <URI>TestURI</URI>
          </lastmark>
          <bookmark>
            <ncxRef>TestNCX</ncxRef>
            <URI>TestURI</URI>
            <timeOffset>1.x.10</timeOffset>
          </bookmark>
          <hilite>
            <hiliteStart>
              <ncxRef>TestNCX</ncxRef>
              <URI>TestURI</URI>
              <timeOffset>1.x.10</timeOffset>
            </hiliteStart>
            <hiliteEnd>
              <ncxRef>TestNCX</ncxRef>
              <URI>TestURI</URI>
              <timeOffset>1.x.20</timeOffset>
            </hiliteEnd>
          </hilite>
        </bookmarkSet>
      </bookmarkObject>
    </updateBookmarks>
  </s:Body>
</s:Envelope>
```

### Service Response to Setting a Bookmark Object

The Service will return a boolean response to indicate if it has successfully updated the bookmark set.

#### Example: SOAP Response to updateBookmarks call

```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
  <s:Header>
    <ActivityId CorrelationId="61811e1f-28fc-421e-90c5-ae6ad3297348" xmlns="http://schemas.microsoft.com/2004/09/ServiceModel/Diagnostics">cd82c796-427a-4f37-98f1-87c860580761</ActivityId>
  </s:Header>
  <s:Body xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <updateBookmarksResponse xmlns="http://www.daisy.org/ns/daisy-online/">
      <updateBookmarksResult>true</updateBookmarksResult>
    </updateBookmarksResponse>
  </s:Body>
</s:Envelope>
```
 
### Fault handling

Under Construction.
