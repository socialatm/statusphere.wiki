## Create the template

Grab a copy of the blank page template here: [Blank page template](https://github.com/socialatm/statusphere-example-app/blob/work-here/src/pages/blank.ts)

Save it as **blank.ts** and add it to the **src/pages** folder

## Add the Page to the router

Open the file [src/routes.ts](https://github.com/socialatm/statusphere-example-app/blob/work-here/src/routes.ts)

At the top of the page in the imports section add your new page:
```
import { blank } from '#/pages/blank'
```
Copy the login route:

```
// Login page
  router.get(
    '/login',
    handler(async (_req, res) => {
      return res.type('html').send(page(login({})))
    })
  )
```
Go to the bottom of the page and you'll see this code:
```
return router
}
```
Paste the login code the you copied just above that and change it to:
```
// Blank page
  router.get(
    '/blank',
    handler(async (req, res) => {
      return res.type('html').send(page(blank({})))
    })
  )
```
Now start your server and go to [http://localhost:8080/blank](http://localhost:8080/blank) and you should see your new page.

## Login to see the page

Currently anybody can see the page. If we require the user to be logged in we'll need to update the page handler:
```
// Blank page
  router.get(
    '/blank',
    handler(async (req, res) => {
      // If the user is signed in, get an agent which communicates with their server
      const agent = await getSessionAgent(req, res, ctx)
      // If the user is not logged in send them to the login page.
      if (!agent) {
        return res.type('html').send(page(login({})))
      }
      return res.type('html').send(page(blank({})))
    })
  )
```
## That's it

We hope you find this helpful.


