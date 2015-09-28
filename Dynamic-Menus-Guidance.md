## Dynamic Menus Draft Guidance

### Introduction
Dynamic menu is flexible menu structure system that server is able to realize, book search menu, configuration menu, and any other menu structure for library service.

This document explains practice usage of DAISY online dynamic menu system. When you compare sample of menu structure and procedure of going through menu items, you can get good examples of how server and reading system communicates. This document is trying to explain not only inside of dynamic menu system, but also preparing steps of session initialization stage, and content item acquisition steps as the result of book search menu.

### Overview of Dynamic menus

Use of Dynamic menu is separated into three typical stages.

1. Log on procedure<br>
During the log on procedure, Server and reading system exchanges about capable functions each other. Reading system informs server what kind of dynamic menu is supported by the reading system. And the server informs to reading system, if the server supports Dynamic menu or not.

2. getQuestions<br>
Choices or questions of Dynamic menus are communicated by "getQuestions" and its responses. It response delivers to the reading system about choice of menu items, or questions for book search. When continues to getQuestions and it responses, it is able to show hierarchic structured menu items.

3. Actions as the result of menu choices<br>
When continues to menu items, it will reaches to contentList, or Label items. As the result of menu selection, the searched book has been added to the bookshelf, or user configurations are updated. When such of end point is delivered to the reading system. Reading system will perform actions to complete dynamic menu actions.

### Log on procedure

#### readingSystemAttributes

Reading system must report to DAISY Online server about capable user interface.

* `supportsMultipleSelections` option is to inform if reading system is able to select multiple choices. In this example, this option is set to `false`.
* `supportsAdvancedDynamicMenus` option is to inform if reading system supports questions dedicated to the contentItem.
* `supportedInputTypes` is list of input type that reading system support.
* `supportedOptionalOperations` is list of capable functionality in Reading system. 

##### Example: readingSystemAttributes

```xml
<readingSystemAttributes xmlns="http://www.daisy.org/ns/daisy-online/">
  <manufacturer>ACME Corporation</manufacturer>
  <model>Pro Phantom III</model>
  <serialNumber>64321</serialNumber>
  <version>1.23</version>
  <config>
    <accessConfig>STREAM_ONLY</accessConfig >
    <supportsMultipleSelections>false</supportsMultipleSelections>
    <supportsAdvancedDynamicMenus>false</supportsAdvancedDynamicMenus>
    <preferredUILanguage>en</preferredUILanguage>
    <supportedContentFormats>
      <contentFormat>ANSI/NISO Z39.86-2005</contentFormat>
      <contentFormat>Daisy 2.02</contentFormat>
    </supportedContentFormats>
    <supportedContentProtectionFormats />
    <supportedMimeTypes>
      <mimeType type="text/plain" xml:lang="en"/>
      <mimeType type="audio/mpeg"/>
    </supportedMimeTypes>
    <supportedInputTypes>
      <input type="TEXT_ALPHANUMERIC"/>
      <input type="AUDIO"/>
    </supportedInputTypes>
    <requiresAudioLabels>false</requiresAudioLabels>
  </config>
</readingSystemAttributes> 
```

##### References

* 4.2. User Authentication and Session Management<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#fundamentals_session
* 4.7.1 Support<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#fundamentals_dynamic_menus_support
* 5.1.3. The setReadingSystemAttributes Operation<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#op_setReadingSystemAttributes

#### serviceAttributes

When DAISY Online server supports DAISY Online menu, `DYNAMIC_MENUS` must be included in option.
As optional functionality, server inform if server accepts `search` and `back` for `getQuestion()` ID by using option of `supportsSearch` and `supportsServerSideBack`. 

##### Example: serviceAttributes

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

##### References

* 4.2. User Authentication and Session Management<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#fundamentals_session
* 4.7.1 Support<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#fundamentals_dynamic_menus_support
* 5.1.7. The getServiceAttributes Operation<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#op_getServiceAttributes

### Example of menu structure

<table>
  <tr>
    <td colspan="4">ID: Q-00 (multipleChoiceQuestion)<br>label: "Main menu. Please select menu option."</td>
  <tr>
  <tr>
    <td colspan="3">ID: C-01<br>label: " Search the library "</td>
    <td colspan="1">ID: C-02<br>label: "Updating the User Profile"</td>
  </tr>
  <tr>
    <td colspan="3">ID: Q-01 (multipleChoiceQuestion)<br>label: "Search menu."</td>
    <td colspan="1" rowspan="4">ID: Q-02-1<br>inputTypes: TEXT_ALPHANUMERIC<br>label: "Your name:"<br><br>ID: Q-02-2<br>inputTypes: TEXT_ALPHANUMERIC<br>label: "Your address:"<br><br>ID: Q-02-3 (multipleChoiceQuestion)<br>label: "Your gender:"<br>-	Choice ID: C-02-3-01 Label: "Male"<br>-	Choice ID: C-02-3-02 Label: "Female"</td>
  </tr>
  <tr>
    <td colspan="1">ID: C-01-01<br>label: "This week newly coming books"</td>
    <td colspan="1">ID: C-01-02<br>label: "Book Search By keyword"</td>
    <td colspan="1">ID: C-01-03<br>label: "Voice search"</td>
  </tr>
  <tr>
    <td colspan="1">contentListRef: weeklynew<br><br>(End Point)</td>
    <td colspan="1">ID: Q-01-02-01<br>inputTypes: TEXT_ALPHANUMERIC<br>label: "Input keyword."</td>
    <td colspan="1">ID: Q-01-03-01<br>inputTypes: AUDIO<br>label: "Please talk search keyword."</td>
  </tr>
  <tr>
    <td colspan="1"></td>
    <td colspan="1">contentListRef: searchresult<br><br>(End Point)</td>
    <td colspan="1">contentListRef: voicesearch<br><br>(End Point)</td>
  </tr>
  <tr>
    <td colspan="1"></td>
    <td colspan="1"></td>
    <td colspan="1"></td>
    <td colspan="1">Label: User Profile configured<br><br>(End Point)</td>
  </tr>
</table>

### Use of getQuestion

#### Opening root menu

getQuestions is primary API of dynamic menu. Reading system calls getQuestions with parameter of "userResponse". "userResponse" has ID of the menu, that indicates menu items that reading system going to retrieve.

When opening dynamic menu, call getQuestions with userResponse ID "default". ID "default" is for getting root menu. When DAISY online server support DAISY Online, support of "default" is mandatory.
There are other reserved ID of "search" and "back". Support of "search" and "back" are optional for server.
When server supports "Search" and "back", it is indicated by serviceAttributes.

If server supports "search", client may have user interface to choice of starting menu from "default" or "search".

##### Example: getQuestions with userResponse ID default

```xml
<getQuestions xmlns="http://www.daisy.org/ns/daisy-online/">
  <userResponses>
    <userResponse questionID="default" />
  </userResponses>
</getQuestions>
```

##### Example: Response
```xml
<questions xmlns="http://www.daisy.org/ns/daisy-online/">
  <multipleChoiceQuestion id="Q-00">
    <label xml:lang="en">
      <text> Main menu. Please select menu option.</text>
    </label>
    <choices>
      <choice id="C-01">
        <label xml:lang="en">
          <text>Search the library</text>
        </label>
      </choice>
      <choice id="C-02">
        <label xml:lang="en">
          <text>Update your profile</text>
        </label>
      </choice>
    </choices>
  </multipleChoiceQuestion>
</questions>
```

##### References

* 4.7.2. Root Question<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#fundamentals_dynamic_menus_root
* 4.7.6. Reserved IDs<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#fundamentals_dynamic_menus_reservedID
* 5.2.6. The getQuestions Operation<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#op_getQuestions

#### Selecting from multipleChoiceQuestion

When getQuestions returns multipleChoiceQuestion, Reading system provides user interface to select one of provided choice 
At the first, reading system may lender the label of question by Text to speech (TTS) or by showing text in the screen. For example of question "Q-00", reading system will show "Main menu. Please select menu option."
Then, reading system may lender label of choice. It may also have a user interface to select among choices.
In the example of question "Q-00", " Search the library" and " Update your profile " are choice of the main menu.
Once a choice is selected, Client calls getQuestions with userResponse ID both of the menu and selected choice.

##### Example: getQuestions with userResponse "Q-00" and "C-01"

```xml
<getQuestions xmlns="http://www.daisy.org/ns/daisy-online/">
  <userResponses>
    <userResponse questionID="Q-00" value="C-01" />
  </userResponses>
</getQuestions>
```

##### Example: Response
By continuing this procedure, dynamic menu is able to realize hierarchical menu structure.
When following example case, response of getQuestion with ID "Q-00", value"C-01" is another multipleChoiceQuestion "Search menu."
Reading system will lender the label "Search menu." And will show choices. 

```xml
<questions xmlns="http://www.daisy.org/ns/daisy-online/">
  <multipleChoiceQuestion id="Q-01">
    <label xml:lang="en">
      <text>Search menu.</text>
    </label>
    <choices>
      <choice id="C-01-01">
        <label xml:lang="en">
          <text>This week newly coming books</text>
        </label>
      </choice>
      <choice id="C-01-02">
        <label xml:lang="en">
          <text>Book Search By keyword</text>
        </label>
      </choice>
      <choice id="C-01-03">
        <label xml:lang="en">
          <text>Voice search</text>
        </label>
      </choice>
    </choices>
  </multipleChoiceQuestion>
</questions>
```

##### References

* 4.7.4. Question Types<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#fundamentals_dynamic_menus_qtypes
* 6.7. The questions Type<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#tp_questions
* multipleChoiceQuestion<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#tp_multipleChoiceQuestion

#### Going "back" to previous menu

There is a case of user would like to go back to previous menu for entering the other option. For this purpose, dynamic menu has reserved ID "Back". When client call getQuestions with "back" ID, server returns previous menu items.
The support of "back" is optional.
When Client supports "back" option, Client may have user interface to go back to previous menu.

To realize "back" option, server has to maintain session to keep current selected menu item.
Back means, going back to previous menu from recently queried menu item.

##### Example: getQuestions with userResponse "back" at the menu position of ID "Q-01":
```xml
<getQuestions xmlns="http://www.daisy.org/ns/daisy-online/">
  <userResponses>
    <userResponse questionID="back"/>
  </userResponses>
</getQuestions>
```

##### Example: Response:

Back from ID"Q-01" going back to upper layer question.

```xml
<questions xmlns="http://www.daisy.org/ns/daisy-online/">
  <multipleChoiceQuestion id="Q-00">
    <label xml:lang="en">
      <text> Main menu. Please select menu option.</text>
    </label>
    <choices>
      <choice id="C-01">
        <label xml:lang="en">
          <text>Search the library</text>
        </label>
      </choice>
      <choice id="C-02">
        <label xml:lang="en">
          <text>Update your profile</text>
        </label>
      </choice>
    </choices>
  </multipleChoiceQuestion>
</questions>
```

##### References
* 4.7.6. Reserved IDs<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#fundamentals_dynamic_menus_reservedID
* userResponse<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#tp_userResponse

### Input questions

#### Input question menu

When user selects choice of searching for contents by keyword, "inputQuestion" is sent from server.
Input question supports following three input type. "TEXT_NUMERIC", "TEXT_ALPHANUMERIC" or "AUDIO".
Client supported input type is already informed to the server by " setReadingSystemAttributes", Server only able to use input type that is supported by the client.

##### Example: getQuestions with userResponse "Q-01" and "C-01-02"

```xml
<getQuestions xmlns="http://www.daisy.org/ns/daisy-online/">
  <userResponses>
    <userResponse questionID="Q-01" value="C-01-02" />
  </userResponses>
</getQuestions>
```

##### Example: Response

```xml
<questions xmlns="http://www.daisy.org/ns/daisy-online/">
  <inputQuestion id="Q-01-02-01">
    <inputTypes>
      <input type="TEXT_ALPHANUMERIC" />
    </inputTypes>
    <label xml:lang="en">
      <text>Input keyword.</text>
    </label>
  </inputQuestion>
</questions>
```

#### User interface of input

Once input question is sent from server, reading system will lender the label of the question.
For example of input question "Q-01-02-01" is "Input keyword".
Then, reading system provide user interface for input.
Number pat, arrow keys, or full keyboard may be used for "TEXT_NUMERIC" or "TEXT_ALPHANUMERIC" input.
For "AUDIO" Reading system may use microphone and recording key.

Once input is done in client, client calls getQuestions with result of input text (or audio).

##### Example: getQuestions with userResponse "Q-01-02-01" and " three little pigs":

Following example shows "three little pigs" as book search keyword.

```xml
<getQuestions xmlns="http://www.daisy.org/ns/daisy-online/">
  <userResponses>
    <userResponse questionID="Q-01-02-01" value="three little pigs" />
  </userResponses>
</getQuestions>
```

##### Example: Response

As a result of question, reference for the content list is returned form the server.

```xml
<questions xmlns="http://www.daisy.org/ns/daisy-online/">
  <contentListRef>L200</contentListRef>
</questions>
```

##### References
* inputQuestion<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#tp_inputQuestion
* inputTypes<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#tp_inputTypes
* input<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#tp_input

#### Combination of questions

For purpose of the advanced search, it is possible to combine two of more questions to get search result.
As the result of input questions, server may return another input question. For example, as the result of input question for author name, another question for issued date can be asked. When using this technique, it is possible to narrowing down the search result by simply continues getQuestions.

Dynamic menu support another way of combine questions.
Questions support combination of multipleChoiceQuestion and input question included in one question response. It is also possible to contain two or more questions.
Example of "Updating the User Profile" explains how questions are combined in one getQuestions call.

##### Example: getQuestions with userResponse "C-02" at "Q-00":

Following is example of getQuestions at Q-00, C-02 "Updating the User Profile".

```xml
<getQuestions xmlns="http://www.daisy.org/ns/daisy-online/">
  <userResponses>
    <userResponse questionID="Q-00" value="C-02" />
  </userResponses>
</getQuestions>
```

##### Example: Content list

This example shows questions, with two input questions, and one multipleChoiceQuestion.
It asks "Input your new user profile."
 And questions are
 "Your name:"
 "Your address:"
"Your gender:"  Male  / Female

Questions can have "label" as optional. This example shows "Input your new user profile." as a child of questions.
When two or more input questions, or multipleQuestions are exists, each input/questions has label to explain what the input/question is.
Other than this, "label" to explain whole of questions can be attached as optional child of "questions"

```xml
<questions xmlns="http://www.daisy.org/ns/daisy-online/">
  <label xml:lang="en">
    <text>Input your new user profile.</text>
  </label>
  <inputQuestion id="Q-02-1">
    <inputTypes>
      <input type="TEXT_ALPHANUMERIC" />
    </inputTypes>
    <label xml:lang="en">
      <text>Your name:</text>
    </label>
  </inputQuestion>
  <inputQuestion id="Q-02-2">
    <inputTypes>
      <input type="TEXT_ALPHANUMERIC" />
    </inputTypes>
    <label xml:lang="en">
      <text>Your address:</text>
    </label>
  </inputQuestion>
  <multipleChoiceQuestion id="Q-02-3">
    <label xml:lang="en">
      <text>Your gender:</text>
    </label>
    <choices>
      <choice id="C-02-3-01">
        <label xml:lang="en">
          <text>Male</text>
        </label>
      </choice>
      <choice id="C-02-3-02">
        <label xml:lang="en">
          <text>Female</text>
        </label>
      </choice>
    </choices>
  </multipleChoiceQuestion>
</questions>
```

##### Example: getQuestions for set of questions:

Following example shows response to the set of questions. As a response, a label end point is returned.

```xml
<getQuestions xmlns="http://www.daisy.org/ns/daisy-online/">
  <userResponses>
    <userResponse questionID="Q-02-1" value="Margaret Asterales" />
    <userResponse questionID="Q-02-2"
                  value="Grubenstrasse 12, 8045 Zurich, Switzerland" />
    <userResponse questionID="Q-02-3" value="C-02-3-02" />
  </userResponses>
</getQuestions>
```

#### label as a End point of dynamic menu

Dynamic menu can be terminated by "label" end point. Example of " Updating the User Profile " shows a label end point with test message of " User Profile configured".
When the menu reached to end point, server system returns "label" to inform results of menu selections. For example when using search menu, and if the search result did not contains any of titles, then server can returns the label with "No title available for this search keyword".

##### Example: Response for question of user profile configuration menu

```xml
<questions xmlns="http://www.daisy.org/ns/daisy-online/">
  <label xml:lang="en">
    <text>Your profile has been updated successfully!</text>
  </label>
</questions>
```

##### References
* 4.7.5. End Points<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#fundamentals_dynamic_menus_endpoints
* label<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#tp_label

### Content list

#### Content list

As the result of selection of choice, or input question, dynamic menu will provide list of contents to the user.
The list is provided by "contentListRef". 
contentListRef is end point of dynamic menu. Once menu is reached to contentListRef, there are no child options under contentListRef.
Dynamic menu has to end with one of "contentListRef" or "label", what are defined as end point.

ContentListRef can be delivered from server with optional "label". When "label" is delivered, the label will contains explanation of content list.

##### Example: Response against "getQuestions" with userResponse "Q-01" and "C-01-01"

```xml
<questions xmlns="http://www.daisy.org/ns/daisy-online/">
  <label xml:lang="en">
    <text> List of this week newly coming books</text>
  </label>
  <contentListRef>L100</contentListRef>
</questions>
```

##### References
* 4.7.5. End Points<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#fundamentals_dynamic_menus_endpoints

#### Listing up content list

Reading system may provide user interface of listing up content list as result of getting response of contentListRef.
Client calls getContentList with dedicated ID to obtain content list. When content list has label, reading system may lender it.
Then, reading system may list up contents. User will select contents from the list. If client has a function to show detail information of the contents, reading system can tell information from "metadata".

It is depends on search result, but when there are large amount of contents in the list, client can separately call getContentList by setting rage.

##### Example: Content list

```xml
<contentList xmlns="http://www.daisy.org/ns/daisy-online/" id=" L100" totalItems="2">
  <label xml:lang="en">
    <text>Please select from this week new titles.</text>
    <audio uri="http://example.com/static/PleaseChooseFrom.mp3" size="12342"/>
  </label>
  <contentItem id="com-example-001" category="BOOK" lastModifiedDate="2015-02-25T09:20:10Z">
    <label xml:lang="en">
      <text>Fun of cooking</text>
      <audio uri="http://example.com/content/titles/FunOf_1.mp3" size="130821"/>
    </label>
    <sample id="FunOf_1-sample"/>
    <metadata xmlns:dc="http://purl.org/dc/elements/1.1/">
      <dc:title>Fun of homemade cupcake</dc:title>
      <dc:identifier>com-example-hp_cos</dc:identifier>
      <dc:format>Daisy 2.02</dc:format>
      <dc:language>en-GB</dc:language>
      <dc:description>Homemade cupcake reflects tradition of family. You can find family history in the way of cooking.</dc:description>
      <narrator>James Green</narrator>
      <size>8119213</size>
    </metadata>
    <accessPermission>STREAM_ONLY</accessPermission >
  </contentItem>
  <contentItem id="com-example-002" category="BOOK" lastModifiedDate="2015-02-26T13:20:10+06:00">
    <label xml:lang="en">
      <text>True story of three little pigs</text>
      <audio uri="http://example.com/content/titles/hp_gf.mp3" size="130821"/>
    </label>
    <sample id="hp_cos-sample"/>
    <metadata xmlns:dc="http://purl.org/dc/elements/1.1/">
      <dc:title>True story of three little pigs</dc:title>
      <dc:identifier>com-example-hp_cos</dc:identifier>
      <dc:format>Daisy 2.02</dc:format>
      <dc:language>en-GB</dc:language>
      <dc:description>Everyone knows about three little pigs. Yes, it is very traditional fairy tale. But, nobody know about  another true story, hidden by mysterious witch.</dc:description>
      <narrator>James Bule</narrator>
      <size>8119213</size>
      <meta name="pdtb2:specVersion" content="2005-1" />    
      <meta name="cover" content="http://example.com/image.png" />
    </metadata>
    <accessPermission>STREAM_ONLY</accessPermission >
  </contentItem>
</contentList>
```

##### References
* 5.1.8. The getContentList Operation<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#op_getContentList
* 5.1.5. The getContentMetadata Operation<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#op_getContentMetadata

#### Sample book

When sample content is available, DAISY online server can put ID of the sample contents in the "metadata".
Reading system may have a user interface to open sample contents.

Reading system will call "getContentResources", then provides playback of sample contents to user.
(Detail of transactions of opening and playback are not described in this document.)

Reading system may have a user interface to terminate playback of sample book. After the termination, reading system may return to content list selection.

##### References
* 6.4. The contentMetadata Type<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#tp_contentMetadata
* sample<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#tp_sample

#### Going "back" to previous question from content list

When going back to previous question form content list, reading system will call "getQuestions" with "back" ID.
Last "questions" sent from server is "contentListRef". When calling "back" from contentListRef, it back to previous "multipleChoiceQuestion" or " inputQuestion".
For example, going "back" from "contentListRef" of "weeklynew" return to question of "Q-01".

##### References
* 4.7.6. Reserved IDs<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#fundamentals_dynamic_menus_reservedID
* userResponse<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#tp_userResponse

### Add content to the bookshelf

#### Add content to the bookshelf

When the content list is provided, and if the list item does not have child of multiplechoice questions, only the action reading system will take is "addContentToBookshelf".
Reading system will provide user interface to confirm user if the user would like to add selected contents to the bookshelf or not.
When selecting contents from contents list, or when trying sample content, once user decided to add the book to the bookshelf, user may operate reading system to issue the content to the bookshelf.

Reading system calls "addContentToBookshelf" to issue the selected content. Reading system is able to call two or more "addContentToBookshelf" when user selected multiple contents to issue.

When book is successfully added to the bookshelf, reading system may start playback of the content, or may show bookshelf with newly issued titles, or may back to the content list.
User interface design after calling "addContentToBookshelf" is very depends on reading system. 

##### References
* 4.7.3. Content Item Question

#### Bookshelf

After reading system calls "addContentToBookshelf", the content is already in bookself.
When reading system obtain bookshelf list and displayed it, user is able to find contents that has been issued from dynamic menu.

To obtain bookshelf, reading system calls "getContentList" with "bookshelf" ID.
Reading system may have user interface to select and play content from bookshelf.
(Detail of transactions of listing bookshelf is not described in this document.)

##### References
* 4.4. Issuing and Transfer of Content<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#fundamentals_content_issuing
* 5.1.8. The getContentList Operation<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#op_getContentList

#### Playback of bookshelf content item

After reading system called "addContentToBookshelf", server may already ready for providing content resources for the content.

Instead showing bookshelf with newly added books, reading system is able to start playback of the content. Reading system calls "getContentResources". Once "resources" is returned to reading system, then it will start playback of contents.
(Detail of transactions of listing bookshelf is not described in this document.)

Reading system behavior after end point of dynamic menu came is very different between reading system designs. 

##### References
* 4.4.2. Downloading and Streaming of Content<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#fundamentals_content_download

### Advanced Dynamic menu

#### Support of advanced dynamic menu

Advanced dynamic menu is functionality that enable server to return options to take as a sub menu of contentList.
When Dynamic menu reaches to contentList, and if the options for the contentList are "Loan to Internet bookshelf", "Loan by CD", or "Mark as favorites", advanced dynamic menu functionality is best way to realize this.
Advanced dynamic menu allows server to add "multipleChoiceQuestion" into the contentItem. Then, server can put choices like "Loan to Internet bookshelf", "Loan by CD", or "Mark as favorites" as a options to take for the content.

To use advanced dynamic menu, reading system must set <supportsAdvancedDynamicMenus> to "ture". 
When this value is false, server system must not add "multipleChoiceQuestion" as a child of contentItem.

##### Example: readingSystemAttributes

```xml
<readingSystemAttributes xmlns="http://www.daisy.org/ns/daisy-online/">
  <manufacturer>ACME Corporation</manufacturer>
  <model>Pro Phantom III</model>
  <serialNumber>64321</serialNumber>
  <version>1.23</version>
  <config>
    <accessConfig>STREAM_ONLY</accessConfig >
    <supportsMultipleSelections>false</supportsMultipleSelections>
    <supportsAdvancedDynamicMenus>false</supportsAdvancedDynamicMenus>
    <preferredUILanguage>en</preferredUILanguage>
    <supportedContentFormats>
      <contentFormat>ANSI/NISO Z39.86-2005</contentFormat>
      <contentFormat>Daisy 2.02</contentFormat>
    </supportedContentFormats>
    <supportedContentProtectionFormats />
    <supportedMimeTypes>
      <mimeType type="text/plain" xml:lang="en"/>
      <mimeType type="audio/mpeg"/>
    </supportedMimeTypes>
    <supportedInputTypes>
      <input type="TEXT_ALPHANUMERIC"/>
      <input type="AUDIO"/>
    </supportedInputTypes>
    <requiresAudioLabels>false</requiresAudioLabels>
  </config>
</readingSystemAttributes> 
```

##### References
* 4.2. User Authentication and Session Management<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#fundamentals_session

#### Questions in the contentItem

Procedures to reach for the contentListRef is same as us usual dynamic menu. Difference between advanced dynamic menu and usual dynamic menu is, "multipleChoiceQuestion" option in the contentItem.

Following example shows three options "Loan to Internet bookshelf", "Loan by CD", or "Mark as favorites" as a child of each contentItem.
multipleChoiceQuestion "L100_com-example-001" is assigned as options for the contentItem id="com-example-001". This example shows you a technique of using combination of content ID in question ID. Then server can determine which content, and action to take when getQuestions issued from reading system.

##### Example: Content list

```xml
<contentList xmlns="http://www.daisy.org/ns/daisy-online/" id=" L100" totalItems="2">
  <label xml:lang="en">
    <text>Please select from this week new titles.</text>
    <audio uri="http://example.com/static/PleaseChooseFrom.mp3" size="12342"/>
  </label>
  <contentItem id="com-example-001" category="BOOK" lastModifiedDate="2015-02-25T09:20:10Z">
    <label xml:lang="en">
      <text>Fun of cooking</text>
      <audio uri="http://example.com/content/titles/FunOf_1.mp3" size="130821"/>
    </label>
    <sample id="FunOf_1-sample"/>
    <metadata xmlns:dc="http://purl.org/dc/elements/1.1/">
      <dc:title>Fun of homemade cupcake</dc:title>
      <dc:identifier>com-example-hp_cos</dc:identifier>
      <dc:format>Daisy 2.02</dc:format>
      <dc:language>en-GB</dc:language>
      <dc:description>Homemade cupcake reflects tradition of family. You can find family history in the way of cooking.</dc:description>
      <narrator>James Green</narrator>
      <size>8119213</size>
    </metadata>
    <accessPermission>STREAM_ONLY</accessPermission >
    <multipleChoiceQuestion id="L100_ com-example-001">
      <label>
        <text>What would you like to do now?</text>
      </label>
      <choices>
        <choice id="LoanByNet">
          <label>
            <text>"Loan to Internet bookshelf</text>
          </label>
        </choice>
        <choice id="LoanByCD">
          <label>
            <text>Loan by CD</text>
          </label>
        </choice>
        <choice id="Mark">
          <label>
            <text>Mark as favorites</text>
          </label>
        </choice>
      </choices>
    </multipleChoiceQuestion>
  </contentItem>
  <contentItem id="com-example-002" category="BOOK" lastModifiedDate="2015-02-26T13:20:10+06:00">
    <label xml:lang="en">
      <text>True story of three little pigs</text>
      <audio uri="http://example.com/content/titles/hp_gf.mp3" size="130821"/>
    </label>
    <sample id="hp_cos-sample"/>
    <metadata xmlns:dc="http://purl.org/dc/elements/1.1/">
      <dc:title>True story of three little pigs</dc:title>
      <dc:identifier>com-example-hp_cos</dc:identifier>
      <dc:format>Daisy 2.02</dc:format>
      <dc:language>en-GB</dc:language>
      <dc:description>Everyone knows about three little pigs. Yes, it is very traditional fairy tale. But, nobody know about  another true story, hidden by mysterious witch.</dc:description>
      <narrator>James Bule</narrator>
      <size>8119213</size>
      <meta name="pdtb2:specVersion" content="2005-1" />    
      <meta name="cover" content="http://example.com/image.png" />
    </metadata>
    <accessPermission>STREAM_ONLY</accessPermission >
    <multipleChoiceQuestion id=" L100_ com-example-002">
      <label>
        <text>What would you like to do now?</text>
      </label>
      <choices>
        <choice id="LoanByNet">
          <label>
            <text>"Loan to Internet bookshelf</text>
          </label>
        </choice>
        <choice id="LoanByCD">
          <label>
            <text>Loan by CD</text>
          </label>
        </choice>
        <choice id="Mark">
          <label>
            <text>Mark as favorites</text>
          </label>
        </choice>
      </choices>
    </multipleChoiceQuestion>
  </contentItem>
</contentList>
```

#### Selecting from multipleChoiceQuestion of contentItem

When multipleChoiceQuestion is provided as child of contentItem, Reading system provides user interface to select one of provided choice.
Reading system may lender the label of question by Text to speech (TTS) or by showing text in the screen. For example of question "L100_com-example-001", reading system will show "What would you like to do now?"
Then, reading system may lender label of choice. It may also have a user interface to select among choices.
In the example, "Loan to Internet bookshelf", "Loan by CD", or "Mark as favorites" are choice of the "Fun of cooking" contentItem.
Once a choice is selected, Client calls getQuestions with userResponse ID both of the menu and selected choice.

As a result of getQuestions, this example shows response of label end point.

##### Example: getQuestions with userResponse "L100_com-example-001" and " LoanByNet":

```xml
<getQuestions xmlns="http://www.daisy.org/ns/daisy-online/">
  <userResponses>
    <userResponse questionID="L100_com-example-001" value="LoanByNet" />
  </userResponses>
</getQuestions>
```

##### Example: Response

```xml
<questions xmlns="http://www.daisy.org/ns/daisy-online/">
  <label xml:lang="en">
    <text>The title is successfully added to your bookshelf!</text>
  </label>
</questions>
```

#### Actions to take as a result of advanced dynamic menu

When getQuestion is issued from reading system, server executes corresponding actions based on choice of users. Server can determine selected choice by looking at question ID. For example, When questionID="L100_com-example-001" value="LoanByNet" is set as parameter of getQuestions, server will add the content "com-example-001" to the bookshelf.
When multipleChoiceQuestion is applied to the contentItem, execution of corresponding actions is in charge of server side. 

Server returns "questions" as a return of getQuestions. This means, server can return "label" or "contentListRef" as an end point of dynamic menu, or "MultipleChoiceQuestion" and/or "inputQuestion".
Because reading system does not have information of action to be taken as a result of choice, Reading system simply continues to render provided questions, and continues dynamic menu.

##### References
* 4.7.3. Content Item Question

### Other Examples

#### Example of "supportsMultipleSelections"

"supportsMultipleSelections" is a functionality of selecting two or more choices from one question.
When the question is designed to select two or more choices, server provides multipleChoiceQuestion with "allowMultipleSelections" attributes true. Reading system will have user interface to select multiple choices. As the result, userResponse in the getQuestions have two or more choice ID.

When reading system supports multiple selections, "supportsMultipleSelections" value become "true" in setReadingSystemAttributes.
Menu items that designed to select multiple selections, "allowMultipleSelections" is true.
Even reading system supports multiple selections, but multiple selections is not allowed at the menu items "allowMultipleSelections" is false.
When reading system does not support multiple selections, server cannot provide menu items with "allowMultipleSelections" true.

Following example is, multiple choice questions of user favorite search category.
User is able to choice from "Comedy ", "Thriller", "Biography", "History", and/or "Fairy tale". User will select one of the choice, or if wants, two or more choices can be selected at once.

##### Example: multipleChoiceQuestion with allowMultipleSelections true

```xml
<questions xmlns="http://www.daisy.org/ns/daisy-online/">
  <multipleChoiceQuestion id="q5" allowMultipleSelections="true">
    <label xml:lang="en">
      <text>Which of the following category(s) would you like to search?</text>
    </label>
    <choices>
      <choice id="c1">
        <label xml:lang="en">
          <text>Comedy</text>
        </label>
      </choice>
      <choice id="c2">
        <label xml:lang="en">
          <text>Thriller</text>
        </label>
      </choice>
      <choice id="c3">
        <label xml:lang="en">
          <text>Biography</text>
        </label>
      </choice>
      <choice id="c4">
        <label xml:lang="en">
          <text>History</text>
        </label>
      </choice>
      <choice id="c5">
        <label xml:lang="en">
          <text>Fairy tale</text>
        </label>
      </choice>
    </choices>
  </multipleChoiceQuestion>
</questions>
```

##### Example: Choice result, with "Comedy" and "Thriller", two choices selected

```xml
<getQuestions xmlns="http://www.daisy.org/ns/daisy-online/">
  <userResponses>
    <userResponse questionID="q5" value="c1" />
    <userResponse questionID="q5" value="c2" />
  </userResponses>
</getQuestions>
```

##### References
* supportsMultipleSelections<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#tp_supportsMultipleSelections
* multipleChoiceQuestion<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#tp_multipleChoiceQuestion

#### Error handling case: Reading system does not support required input type

There is a case that reading system does not support input type that server needs.
For example, server requires TEXT_ALPHA_NUMERIC input for book search, but Client does not support alphabet input.

When this happened, sever is able to return "label" to inform the situation to user.
Input type reading system supported is already informed by setReadingSystemAttributes. Sever may be able to return label at the timing of opening the dynamic menu, or at the timing of the search menu selected.

Or, server is able to hide menu items that require input items. For example, when dynamic menu have search menu by keyword, and multipleChoiceQuestion menu to listing up latest popular contents, server will be able to show only multipleChoiceQuestion menu.

Server is allowed to return one of Faults message to reading system. However, when using label end point, server is able to inform detail of error reason. And more, after reaching to error case, user may able to back to previous menu option, when server supports getQuestions "back". This is benefit of using label for error handling, instead of fault case.

##### References
* 5.1.3. The setReadingSystemAttributes Operation<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#op_setReadingSystemAttributes
* inputTypes<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#tp_inputTypes
* input<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#tp_input

#### Error handling case: Fault error

DAISY Online protocol defines Fault error cases to handle error situation. Once Fault error happens, Server will difficult to truck current selections of dynamic menu items. Reading system will difficult to respond getQuestions to resume suitable dynamic menu conditions.
This means, once Fault error happens, both server and reading system are not able to continue dynamic menu selections.

Error handing design of Fault error case is very depends on reading system design, however it is usual when Fault error happens, Reading system gives error prompt and exit from dynamic menu.

##### References
* 5.3. Faults<br>
http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#apiReferenceFaults
