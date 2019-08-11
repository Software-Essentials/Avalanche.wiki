## `class AVAMailer`

Email templates should be created in `/app/templates/emails`.

Before you start, don't forget to `require()` the `AVAMailer` into each file you will be using it in.

You could name your template `myEmailTemplate.hbs` for example.
And it could look something like this for example:
```
<!DOCTYPE html>
<html>
  <head>
    <title></title>
  </head>
  <body>
    <h1>{{opening}}</h1>
    <p>{{message}}</p>
    <i>Kind regards,<br />The MyApp company</i>
  </body>
</html>
```

**Sending an email:**
Sending an email is easy; You need the following things:
* Your recipient email address
* The email subject
* The template name (as explained above)
* Your context hash. (the variables that are placed in your template)
```
const context = {
  opening: "Hello there!",
  message: "I will appear in the email template."
};
new AVAMailer().sendMail("recipient@example.com", "An email from example.com", "myEmailTemplate", context, (success) => {
});
```