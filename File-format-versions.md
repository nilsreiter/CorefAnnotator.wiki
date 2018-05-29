From time to time, a change in the file format becomes necessary. Specifically, this means changes in the UIMA type system. This page lists the different versions of the type system, and the versions of the program they are used with.

| Type system version | Application version | 
| ------------------- | ------------------- |
| v1                  | 1.5 - ?             |
| LEGACY              | 1.0.0-alpha1 - 1.4  |

## Conversion



## Format documentation
### v1

### Legacy
This is the type system that has been used from the start. It does not contain a version number, which is why it's called legacy.


#### de.unistuttgart.ims.coref.annotator.api.Mention 
Inherits from: `uima.tcas.Annotation`

Description: 

##### Features
| Name | Description | Range |
| ---- | ----------- | ----- |
| Entity |  | de.unistuttgart.ims.coref.annotator.api.Entity |
| Discontinuous |  | de.unistuttgart.ims.coref.annotator.api.DetachedMentionPart |
| Flags |  | uima.cas.StringArray |

#### de.unistuttgart.ims.coref.annotator.api.Entity 
Inherits from: `uima.cas.TOP`

Description: 

##### Features
| Name | Description | Range |
| ---- | ----------- | ----- |
| Label |  | uima.cas.String |
| Color |  | uima.cas.Integer |
| Key |  | uima.cas.String |
| Flags |  | uima.cas.StringArray |
| Hidden |  | uima.cas.Boolean |
| XmlId |  | uima.cas.String |

#### de.unistuttgart.ims.coref.annotator.api.EntityGroup 
Inherits from: `de.unistuttgart.ims.coref.annotator.api.Entity`

Description: 

##### Features
| Name | Description | Range |
| ---- | ----------- | ----- |
| Members |  | uima.cas.FSArray |

#### de.unistuttgart.ims.coref.annotator.api.DetachedMentionPart
			 
Inherits from: `uima.tcas.Annotation`

Description: 

##### Features
| Name | Description | Range |
| ---- | ----------- | ----- |
| Mention |  | de.unistuttgart.ims.coref.annotator.api.Mention |

#### de.unistuttgart.ims.coref.annotator.api.Comment 
Inherits from: `uima.cas.TOP`

Description: 

##### Features
| Name | Description | Range |
| ---- | ----------- | ----- |
| Author |  | uima.cas.String |
| Value |  | uima.cas.String |

#### de.unistuttgart.ims.coref.annotator.api.MentionComment 
Inherits from: `de.unistuttgart.ims.coref.annotator.api.Comment
			`

Description: 

##### Features
| Name | Description | Range |
| ---- | ----------- | ----- |
| Mention |  | de.unistuttgart.ims.coref.annotator.api.Mention |

#### de.unistuttgart.ims.coref.annotator.api.AnnotationComment
			 
Inherits from: `de.unistuttgart.ims.coref.annotator.api.Comment
			`

Description: 

##### Features
| Name | Description | Range |
| ---- | ----------- | ----- |
| Annotation |  | uima.tcas.Annotation |

#### de.unistuttgart.ims.coref.annotator.api.CommentAnchor 
Inherits from: `uima.tcas.Annotation`