This fork has additional actions and filters for custom modules.

### **Custom handling of whether to set fetched emails as seen on mail server:**
`app/Console/Commands/FetchEmails.php:1138`

`$flag = \Eventy::filter('fetch_emails.set_seen_flag', ['Seen'], $message, $mailbox);`

### **Action for failed login event, enabling use of fail2ban**
`app/Listeners/LogFailedLogin.php:28`

`\Eventy::action('listeners.failed_login', $event);`