### Get feeds that an actor created

If the actor has not created any feeds it returns undefined.

```
// Fetch the user's feeds
			const id: string = agent.did!;

			const feed = await agent.app.bsky.feed.getActorFeeds({
				actor: id,
				limit: 50,
			});

			const { feed: postsArray, cursor: nextPage } = feed.data;
			console.log(postsArray);
```

### get the default Bluesky feeds

If you want just the Bluesky feeds you can do this but they are also included below.

```
const defaultFeeds = await agent.app.bsky.feed.getFeedGenerators({
  feeds: [
    'at://did:plc:z72i7hdynmk6r22z27h6tvur/app.bsky.feed.generator/whats-hot',
    'at://did:plc:z72i7hdynmk6r22z27h6tvur/app.bsky.feed.generator/following',
    'at://did:plc:z72i7hdynmk6r22z27h6tvur/app.bsky.feed.generator/for-you'
  ]
});
```
### Get your saved feeds

returns an array of the actors preferences. `[9]` is your saved feeds.
```
const preferences = await agent.app.bsky.actor.getPreferences();
const savedFeeds = preferences.data.preferences[9];
```
