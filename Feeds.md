### Get feeds that an actor created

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
