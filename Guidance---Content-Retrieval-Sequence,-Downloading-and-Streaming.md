## Content Retrieval Sequence, Downloading and Streaming

When a valid session has been established, Content can be Downloaded or Streamed from the Service to the Reading System. This guidance serves to assist developers when setting up this communication.

In order to Download or Stream Content from a Service, a Reading System should perform the following:

1. Get an updated list of the available Content items from the Service.
2. Let the User select a Content item and an access type.
3. Get the list of resources for the selected Content item.
4. Perform the actual Download or begin Streaming and playback.

### Content lists and the Bookshelf

The most common way for Reading Systems to synchronize the list of available Content items for the User is through the special Content list with the reserved ```id``` ```"bookshelf"```. For simplicity, we refer to this Content list as the Bookshelf during this guidance.

Understanding Content lists in general and the Bookshelf in particular is vital to be able to perform correct Content synchronization. Before explaining the steps outlined above, we therefore here first highlight the most important aspects of Content lists.

#### Content lists

A Content list is a collection of Content items which is either the result to a direct call to the operation ```getContentList()``` or the endpoint in a dynamic menu. Dynamic menues are explained in detail in other parts of the Guidance. The structure of Content lists are however the same for both cases.

The type for Content lists is ```contentList``` and it has the following attributes:
* ```id```
* ```totalItems```
* ```firstItem```
* ```lastItem```

A ```contentList``` may also have a label to be presented to the User by the Reading System.

There exists one reserved ```id```, the ```"bookshelf"```. Besides this, the Service can name identifiers for Content lists in the way it finds most appropriate.

The Service may return just a subset of the entire Content list to the Reading System, either for performance reasons on the Service or because the Reading System requested it to do so in the ```getContentList()``` call. The attributes ```totalItems```, ```firstItem``` and ```lastItem``` communicates which subset of the total Content list a specific ```contentList``` represents.

#### Content items
Each Content item in a ```contentList``` is a ```contentItem``` element. For a complete description on all properties and attributes for ```contentItem```, please see 7.14 in the DODP v2 specification. Here we will just highlight the most fundamental and important parts.

The following attributes are specified for a ```contentItem```:
* ```id```
* ```firstAccessedDate```
* ```lastAccessedDate```
* ```lastModifiedDate```
* ```category```
* ```subCategory```
* ```returnBy```
* ```hasBookmarks```

The ```id``` attribute holds the Content Identifier of the Content item. There are no reserved values for it. 

```firstAccessedDate``` is an indication to the Reading System whether this is a new Content item.

```lastModifiedDate``` is an indication to the Reading System whether this Content item has been consumed before.

```lastModifiedDate``` should be used by the Reading System to check if its stored resources for this Content item needs to be refreshed.

```category``` and ```subCategory``` is a way to group Content items into an hierarchy of two levels.

If existing, the ```returnBy``` attribute informs when this Content item must be returned and removed from the Reading System and a finally ```hasBookmarks``` is a shortcut for Reading Systems that are interested in knowing if Content list items have bookmarks.

The following properties are specified for a ```contentItem```:
* ```label```
* ```sample```
* ```metadata```
* ```categoryLabel```
* ```subCategoryLabel```
* ```accessPermission```
* ```lastmark```
* ```multipleChoiceQuestion```

The ```label``` is expected to be presented to the User by the Reading System and the ```sample``` may contain a short appetizer for it to the User.

An important and significant update in DODP v2 as compared with DODP v1 is that the ```metadata``` is available directly as a property on the ```contentItem```. This means that no extra call is required from the Reading System to the Service just to retrieve the ```metadata```. This is actually one of the most significant optimization improvements in DODP v2. The complete list of properties for ```metadata``` can be found in 7.31 in the DODP v2 specification.

The ```categoryLabel``` and ```subCategoryLabel``` are User friendly labels for the corresponding attributes ```category``` and ```subCategory```.

A ```contentItem``` has one or more allowed access permissions which is set in its ```accessPermission``` property. Possible permissions are streaming, download, restricted download and automatic download. The definition of all values for ```accessPermission``` (the allowed combinations) and their descriptions can be found in 7.2 in the DODP v2 specification. 

If available, ```lastmark``` holds the last known reading position.

Finally, ```multipleChoiceQuestion``` can be used in Content lists returned in dynamic menues and the ```multipleChoiceQuestion``` of the ```contentItem``` then represents the context menu for that Content item.

#### Example of a Content list

Taken from 6.4.1 in the DODP v2 specification, here is an example of a rather full Content list:
```xml
<contentList xmlns="http://www.daisy.org/ns/daisy-online/" id="cl123" totalItems="2">
  <label xml:lang="en">
    <text>Please select from these publications.</text>
    <audio uri="http://example.com/static/PleaseChooseFrom.mp3" size="12342"/>
  </label>
  <contentItem id="com-example-001" category="BOOK" lastModifiedDate="2015-02-25T09:20:10Z">
    <label xml:lang="en">
      <text>Harry Potter and the Chamber of Secrets</text>
      <audio uri="http://example.com/content/titles/hp_cs.mp3" size="130821"/>
    </label>
    <sample id="hp_cos-sample"/>
    <metadata xmlns:dc="http://purl.org/dc/elements/1.1/">
      <dc:title>Harry Potter and the Chamber of Secrets</dc:title>
      <dc:identifier>com-example-hp_cos</dc:identifier>
      <dc:format>Daisy 2.02</dc:format>
      <dc:language>en-GB</dc:language>
      <dc:description>Harry ignores warnings not to return to Hogwarts, only to find the school plagued by a series of mysterious attacks and a strange voice haunting him.</dc:description>
      <narrator>Mary Svensson</narrator>
      <size>8119213</size>
    </metadata>
    <accessPermission>STREAM_ONLY</accessPermission >
  </contentItem>
  <contentItem id="com-example-002" category="BOOK" lastModifiedDate="2015-02-26T13:20:10+06:00">
    <label xml:lang="en">
      <text>Harry Potter and the Goblet of Fire</text>
      <audio uri="http://example.com/content/titles/hp_gf.mp3" size="130821"/>
    </label>
    <sample id="hp_cos-sample"/>
    <metadata xmlns:dc="http://purl.org/dc/elements/1.1/">
      <dc:title>Harry Potter and the Goblet of Fire</dc:title>
      <dc:identifier>com-example-hp_cos</dc:identifier>
      <dc:format>Daisy 2.02</dc:format>
      <dc:language>en-GB</dc:language>
      <dc:description>Harry ignores warnings not to return to Hogwarts, only to find the school plagued by a series of mysterious attacks and a strange voice haunting him.</dc:description>
      <narrator>Mary Svensson</narrator>
      <size>8119213</size>
      <meta name="pdtb2:specVersion" content="2005-1" />    
      <meta name="cover" content="http://example.com/image.png" />
    </metadata>
    <accessPermission>STREAM_ONLY</accessPermission >
    <multipleChoiceQuestion id="contentId_cl123">
      <label>
        <text>What would you like to do now?</text>
      </label>
      <choices>
        <choice id="loanItem">
          <label>
            <text>Loan Book</text>
          </label>
        </choice>
        <choice id="addToWishList">
          <label>
            <text>Add to Wish List</text>
          </label>
        </choice>
      </choices>
    </multipleChoiceQuestion>
  </contentItem>
</contentList>
```

### Get an updated list of the available Content items from the Service
Reading Systems are expected to keep a local cache of the Bookshelf in order to be able to present it to the User when the Reading System is off-line. 

The latest version of the complete Bookshelf is requested by the Reading System by making the call ```getContentList("bookshelf", 0, -1)```.

Once received, the Reading System should inspect and compare the new Bookshelf with the previous, cached, version. There are a few key aspects for the Reading System to pay extra attention to:

* Content items that have an updated ```returnBy```. Content items having the new ```returnBy``` in the past need to be returned by calling ```returnContent()``` for it.
* Content items where ```lastModifiedDate``` has been updated. For those Content items the resources need to be retrieved again prior to playback.
* Items that have disappeared in the new Bookshelf should no longer be presented to the User by the Reading System in the Bookshelf. All streamed or restricted downloaded resources for the Content item must be removed. Downloaded content that has been manually transferred to external media may continue to exist in that location.
* New Content items (where ```firstAccessedDate``` is omitted) should be indicated in a clear way in the Reading System, so that the User easily can find them.

### Let the User select Content item and access type
The next step is for the Reading System to present the Bookshelf in a way so the User can get a good overview of the available Content items. The access permissions for each Content item should reflect which access types are available to the user for that Content item.

For example, when a Content item is available for both streaming and download, the User should have the possibility to choose which method to use.

### Get the list of resources for a Content item
Once the user has made its selection, the Reading System needs to request information on the resources for the Content item from the Service unless the resources are already known to the Reading System due to an earlier access to that Content item.

To request the resources, the Reading System calls the operation ```getContentResources()``` with the Content Identifier and the access type as the parameters.

Valid values for the access type are:
* ```"STREAM"```
* ```"DOWNLOAD"```
* ```"AUTOMATIC_DOWNLOAD"```

An important note to make here is that if the access type changes (for example from ```"DOWNLOAD"``` to ```"STREAM"```) the Reading System must issue a new call to ```getContentResources()``` since the resources may differ based on  access type.

#### Resources

The result from the call to ```getContentResources()``` has the type ```resources```, which has a single attribute ```lastModifiedDate```, which should reflect the last modified resource and should match the corresponding value in the ```contentItem```.

The ```resources``` has one or more ```resource``` sub elements.

The following attributes are specified for a ```resource```:
* ```uri```
* ```mimeType```
* ```size```
* ```localURI```
* ```lastModifiedDate```
* ```serverSideHash```

The ```resource``` type has both a ```uri``` and a ```localURI``` attribute. ```localURI``` is a local name for the Reading System to use to reference the resource, while ```uri``` is the location of the resource's data. This system lets a Service provide resources with arbitrary URIs (such as those served by a script), while allowing Reading Systems to follow internal links in a Content item, such as in a DAISY DTB. The ```localURI``` path is relative to the root path of the Content item. 

A Reading System should not use the ```uri``` attribute to name resources locally, as the URIs may resolve to scripts or other content delivery mechanisms. 

Reading Systems may use the MIME type information in the ```mimeType``` attribute of a resource to order the transfer of resources. For example, a Streaming Reading System may retrieve the OPF, NCX and SMIL files of a DAISY Digital Talking Book to provide the User full navigation before downloading any audio data. 

The ```size``` attribute contains the size of the resource in bytes and the ```lastModifiedDate``` indicates when this specific resource was last updated at the Service.

Finally, ```serverSideHash``` is an optional server side hash of the resource.

The Service may freely choose which algorithm to use for calculating the ```serverSideHash```. It is required for the ```serverSideHash``` to remain constant while the resource is unchanged and the same algorithm must be used for calculating the ```serverSideHash``` for all resources.

By examining the ```localURI```, the ```lastModifiedDate``` and the ```serverSideHash``` attributes of resources combined, Reading Systems can identify duplicate resources for a Content item, provided by multiple calls to ```getContentResources()```, with various ```methodHint``` parameters provided.

#### Packages

The ```resources``` may also have zero or more ```package``` sub elements.

The ```package``` element contains 1 or more ```resourceRef``` sub elements. For the ```resourceRef``` sub elements, the ```localURI``` should match the ```localURI``` of a ```resource```, indicating that the matched resource can be found in the package.

The following attributes are specified for a ```package```:
* ```uri```
* ```mimeType```
* ```size```
* ```lastModifiedDate```

The ```uri``` attribute contains the URI of a package in which the resource can be found.

The value of this attribute refers to a URI, which the Reading System may choose to download instead of the ```uri``` attribute of the individual resources.

The Service thus has the possibility to group one or more resources into one package, such as all text resources of an audio book.

The ```mimeType``` attribute indicates to the Reading System how to unpack the package.

The ```size``` attribute contains the size of the package in bytes and the ```lastModifiedDate``` indicates when this package was last updated at the Service.

#### Example of resources

Taken from 6.12.1 in the DODP v2 specification, here is an example of a resources instance where a few resources can also be downloaded as part of a package.

```xml
<resources xmlns="http://www.daisy.org/ns/daisy-online/" lastModifiedDate="2015-02-26T13:20:10+06:00" >
  <resource mimeType="text/xml" size="123456" uri="https://example.com/content/get.php?a123891" localURI="package.opf" lastModifiedDate="2015-02-26T13:20:10+06:00" />
  <resource mimeType="application/x-dtbncx+xml" size="123456" uri="https://example.com/content/get.php?a123892" localURI="nav.ncx" lastModifiedDate="2015-02-25T09:20:10Z" />
  <resource mimeType="application/smil" size="567890" uri="https://example.com/content/get.php?a123893" localURI="chapter_1.smil" lastModifiedDate="2015-02-25T09:20:10Z" />
  <resource mimeType="audio/mpeg" size="123456789" uri="https://example.com/content/get.php?a123894" localURI="chapter_1.mp3" lastModifiedDate="2015-02-25T09:20:10Z" />
  <package mimeType="application/zip" size="987" uri="https://example.com/content/get.php?123" lastModifiedDate="2015-02-26T13:20:10+06:00">
    <resourceRef localURI="package.opf" />
    <resourceRef localURI="nav.ncx" />
    <resourceRef localURI="chapter_1.smil" />
  </package>
</resources>
```


### Perform Download or begin Streaming and playback

When a Reading System attempts to Stream DAISY content, it should ensure files are retrieved in a logical order to prevent excessive calls and load on Services for retrieving non required files. For example the Reading System will access the NCC or NCX files, and by interrogating their contents determine the files that are needed to begin Streaming. This ensures that retrieving all resources is not required to begin Streaming.

A Reading System may wish to perform Automatic Download. It may do so by providing either ```"DOWNLOAD_ONLY"```, ```"STREAM_AND_DOWNLOAD"```, ```"STREAM_AND_RESTRICTED_DOWNLOAD"``` or ```"RESTRICTED_DOWNLOAD_ONLY"``` as the value for the ```accessConfig``` in the ```readingSystemAttributes```. Then any ```contentItem``` returned from the Service having its ```accessPermission``` set to either ```"DOWNLOAD_ONLY_AUTOMATIC_ALLOWED"```, ```"STREAM_AND_DOWNLOAD_AUTOMATIC_ALLOWED"```, ```"STREAM_AND_RESTRICTED_DOWNLOAD_AUTOMATIC_ALLOWED"``` or ```"RESTRICTED_DOWNLOAD_ONLY_AUTOMATIC_ALLOWED"``` is available for Automatic Download.

If the property ```progressStateOperationAllowed``` in the ```serviceAttributes``` is set to ```true```, the Reading System may call the operation ```setProgressState()``` to to indicate the state in which a current Streaming or Download operation for a Content item is in. The parameters to ```setProgressState()``` are ```contentID``` and ```state```.

Allowed values for the ```state``` parameter are:
* ```"START"```: A Download or Streaming is beginning which would result in resources returned by ```getContentResources()``` being accessed.
* ```"PAUSE"```: A Download or Streaming is being paused. This is valid from a ```"START"``` state.
* ```"RESUME"```: A Download or Streaming is being resumed. This is valid from a ```"PAUSE"``` state.
* ```"FINISH"```: A Download or Streaming is finished. This is valid from either a ```"START"```, ```"PAUSE"``` or ```"RESUME"``` state.



