![Web-notification-diagram](https://github.com/things-factory/shell/blob/_wiki_assets/_wiki/assets/web-notification-diagram.png)

# how to use
```ts
import { sendNotification } from '@things-factory/shell'

// in graphql or rest api
// ... some logic

const url = new URL('https://demo.opa-x.com')
url.pathname = '/domain/demo/board-viewer/6eb389e6-5b11-4c76-8924-64994f02347d'
const msg = {
  title: 'Test notification!', // message title
  body: 'test!', // message body
  url: url.toString() // url to open browser on notification click
}
sendNotification({
  receiver: 'b7b31176-8354-4035-8e86-69bf8543c194', // ID column of the user table
  message: JSON.stringify(msg)
})


```