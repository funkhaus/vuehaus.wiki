# Advanced
## Asynchronous Issues

Sometimes on Vuepress sites, especially if you’re on a slower connection, you might see the incorrect content for a moment when you switch to a new page.

Below is a gif showing the problem in three states (with a slowed connection to exaggerate the effect):


1. The front page (“I’m front page content”) displays correctly. The user navigates to the About page.
2. The About template (“I’m the About page template!”) displays the incorrect content (“I’m front page content”) for a few seconds.
3. The About page displays correctly.


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1520866110262_FOWC.gif)


**What’s happening here?** Vuepress loads all templates at once when a user loads the site. This means that whenever a user navigates to a different page, the template for that page (including any hardcoded text) will be immediately available.

The data for that page, however - its title, content, and so on - need to be fetched from the server, and until that data come back from the server, the `$store.state.loop` will still reflect the old Loop. This creates a delay in which the new template is rendering the old content.

This delay only happens the first time you navigate to a new page - the page JSON is stored in a cache when it’s retrieved, so returning to a previously-accessed page will be instantaneous.

**Solutions**
Vuepress has a few built-in solutions to this problem of asynchronous data:


1. **Use** `**$store.getters.post**`**.** If we replaced the old value of `post` from `AboutUs.vue`:
  
    computed: {
        post(){
          return this.$store.state.loop[0]
        }
      }


  with a special [getter](https://vuex.vuejs.org/en/getters.html) called `post`:
  
    computed: {
        post(){
          return this.$store.getters.post
        }
      }
  
  that getter will automatically return an empty object while we’re waiting for a response from the server. There will still be a delay while new page data come back from the server, but we can have more control over how it renders - for example, rendering a loading widget if `post` is an empty object.
  
  If you want to get rid of the delay almost entirely, though, there’s one more option available: the cache crawler.


2. **Use the Cache Crawler.**  


  `src/utils/cache-crawler.js` is the Cache Crawler, which dramatically speeds up Vuepress sites but is deactivated by default. ****The cache crawler looks for links in menus and `$store.state.loop`, checks the Vuepress cache for those pages, and loads them into that cache if they don’t exist yet.


  This can almost eliminate the delay while waiting for page requests, but it results in extra network requests that the user didn’t ask for. While those network requests are lightweight (an average page’s JSON data in Vuepress are usually about 5kb without gzip), we didn’t want to make those extra requests built in by default, since each site’s needs are different.
  
  **You can activate the cache crawler by uncommenting the** `**import**` **statement and** `**CacheCrawler.onNewPage()**` **call in** `**src/utils/store.js**`**. We highly recommend doing so on virtually any Vuepress site, but wanted to leave the initial decision up to developers.**
