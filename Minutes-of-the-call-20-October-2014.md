__NOTOC__
= DAISY Online Delivery Protocol (DODP) Refresh call =
Monday 20 October 2014 11am UTC

== Basic roll call: ==
Claudio Montalban(Chair), Fredrik Schill, Edmar Schut, Dominic Labbé, Jelle Martijn Kok, Nick Williamson, Dave Andrew, Takuro Shiroki, Hiro Fujimori, Andrew Furlong, Daniel Ainasoja.

Regrets: 
Dave Gunn

== Actions from previous meeting: ==
Ongoing - All: please engage with the requirement issues on GitHub to suggest details to enhance the requirement.

== Progressing Specific Requirements ==
The Fredrik and Claudio have selected the following requirements to discuss this week:

=== Revisiting Requirement 34: Move returnBy to contentMetadata ===
https://github.com/daisy/DAISY-Online-Refresh/wiki/DODPRequirementsAnalysis#Requirement_34_Move_returnBy_to_contentMetadata
What: We require the Return By date to be shifted from GetContentresources to GetContentMetadata as it serves no purpose where it is.
Use case: A device calls GetContentMetadata and receives the ReturnBy date associated to the given Content Item.
Issue tracker: https://github.com/daisy/DAISY-Online-Refresh/issues/34

Fredrik: With input from Takuro and Dominic it was agreed to shift the Return By Date from get GetContentResources to GetContentMetadata. The issue is closed.

=== Requirement 8: Custom error message for denied content ===
https://github.com/daisy/DAISY-Online-Refresh/issues/8
What: We require the ability for a device to receive a custom message from the service when a download or stream action is denied.
Why: Notes/Comments: This custom message would not be of use to a device without synthetic voice. This may mean a generic exception code is also required covering this condition - eg. Download not allowed at this time.

Jelle: The <detail> section in an soap <fault> may contain any kind of sub nodes. So if we define in the wsdl that the detail also may contain a <label> tag, the reading service may (optionally) give a human readable and playable error message.

It might be wise to explicitly mention that these labels should be human readable and not to be confused with the already present <faultstring> which is likely (very) technical.

Fredrik: Agreed to incorporate Jelles suggestion on the issue tracker and re visit this issue next week for closing.

=== Requirement 21: Clarification of lastItem in content lists ===
https://github.com/daisy/DAISY-Online-Refresh/issues/21
What: We require a Best Practice statement that discusses the use of lastitem parameter in GetContentList, that explains that a Device should carefully manage the page size as some services (especially Search ) can result in thousands of results being returned.

Fredrik: I propose we allow Services to return another range than what is being requested by the RS in the getContentlist request according to the following best practice statement.

Two scenarios exist:
 1.
The RS does not specify any firstItem / lastItem range in the getContentlist request.
 In this case the service should try to return the complete list if possible, but may return it in multiple chunks if needed for performance reasons.

 2.
The RS specifies a firstItem / lastItem range in the getContentlist request.
 In this case the Service should try to return exactly this range. The Service may return a smaller range (for example if there is not enough items to fill the list or for performance reasons). However, the Service may not return a larger range than what is being requested by the RS.

After discussing any possible impact of RS, the issue was agreed to and closed.

=== Requirement 28: Support for content audio samples ===
https://github.com/daisy/DAISY-Online-Refresh/issues/28
What: We require the ability to send samples of an Audio content item to a device.

Claudio: This is part of the current standard as outlined in http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#tp_sample 

Claudio: No one in the call believed this needed further clarification and was agreed to close it pending response from Bert from Pyxima.

=== Requirement 29: Support for content synopsis ===
https://github.com/daisy/DAISY-Online-Refresh/issues/29
What: We require the ability to send a synopsis for a content item to a device.

Claudio: We should expand the documentation to explain the RS can use dc:description in ContentMeta as the source for the synopsis.
Fredrik: Do we need Audio files for human narrated Synopsis to be available to RS?

A decision was reached the the text available in DC description would suffuice. The issue is closed.

== Next steps ==
Using the GitHub Issue Tracker to progress requirements. Specifically proposals for implementing the requirements.
https://github.com/daisy/DAISY-Online-Refresh/issues

== AOB ==

== Next meeting ==
Monday 27 October 11am UTC will be chaired by Dave.
