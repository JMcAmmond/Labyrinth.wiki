All widgets are inside the `partials/widget` directory. Each widget may be called anywhere on the page provided it is called with the required parameters
and following any special instructions given. (etc. comment widget must be container within `{{#post}}{{/post}}` block and disqus variable must be configured.)

### Available Widgets:
##### Name: newsletter
* Mandatory Variables: 
    * subscriptionURL
* Special Instructions: 
    * none
* Variables:

| Variable Name       | Expected      | Default                       | Mandatory     |
|---------------------|---------------|-------------------------------|---------------|
| title:              | string        |                               | false         |
| body:               | string        |                               | false         |
| subscriptionURL:    | string        |                               | true          |
| buttonText:         | string        | Submit                        | false         |



##### Name: text
* Mandatory Variables: 
    * body
* Special Instructions: 
    * none
* Variables:

| Variable Name       | Expected      | Default                       | Mandatory     |
|---------------------|---------------|-------------------------------|---------------|
| title:              | string        |                               | false         |
| body:               | string/html   |                               | true          |



##### Name: comments
* Mandatory Variables: 
    * none
* Special Instructions:
    * Must be contained with in `{{#post}}{{/post}}` block and disqus variable must be entered into 'custom/config.hbs'
* Variables:

| Variable Name       | Expected      | Default                       | Mandatory     |
|---------------------|---------------|-------------------------------|---------------|
|                     |               |                               |               |



##### Name: author
* Mandatory Variables: 
    * none
* Special Instructions: 
    * Widget will only show if author has a bio. This information is entered in on the ghost settings panel.
* Variables:

| Variable Name       | Expected      | Default                       | Mandatory     |
|---------------------|---------------|-------------------------------|---------------|
|                     |               |                               |               |



##### Name: share-post
* Mandatory Variables: 
    * none
* Special Instructions: 
    * none
* Variables:

| Variable Name       | Expected      | Default                       | Mandatory     |
|---------------------|---------------|-------------------------------|---------------|
| title               | string        |                               | false         |



##### Name: follow
* Mandatory Variables: 
    * none
* Special Instructions: 
    * Simply changing a social media variable to false will stop it from showing on the page
* Variables:

| Variable Name       | Expected      | Default                       | Mandatory     |
|---------------------|---------------|-------------------------------|---------------|
| title:              | string        |                               | false         |
| facebook:           | boolean       |                               | false         |
| facebookURL:        | string        |                               | false         |
| google:             | boolean       |                               | false         |
| googleURL:          | string        |                               | false         |
| twitter:            | boolean       |                               | false         |
| twitterURL:         | string        |                               | false         |
| dribbble:           | boolean       |                               | false         |
| dribbbleURL:        | string        |                               | false         |
| instagram:          | boolean       |                               | false         |
| instagramURL:       | string        |                               | false         |
| github:             | boolean       |                               | false         |
| githubURL:          | string        |                               | false         |
| youtube:            | boolean       |                               | false         |
| youtubeURL:         | string        |                               | false         |
| pinterest:          | boolean       |                               | false         |
| pinterestURL:       | string        |                               | false         |
| linkedin:           | boolean       |                               | false         |
| linkedinURL:        | string        |                               | false         |
| skype:              | boolean       |                               | false         |
| skypeURL:           | string        |                               | false         |
| tumblr:             | boolean       |                               | false         |
| tumblrURL:          | string        |                               | false         |
| rss:                | boolean       |                               | false         |