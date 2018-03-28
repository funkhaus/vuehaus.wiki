# Vuepress Tutorial
**Vuepress** is a boilerplate template used to build fast, responsive [Vue.js](https://vuejs.org/) sites with the reliability and wide support of [WordPress](https://wordpress.org/). It’s built and maintained by [Funkhaus](http://funkhaus.us/). You can see some example uses of Vuepress here:


- [Machine Sound](http://www.machinesound.co/)
- [other sites]
## Prerequisites

You should have at least some familiarity with the following before working with Vuepress:

- Node & NPM
- Vue.js
- WordPress

Vuepress also uses Vuex and the Vue Router, but it isn’t necessary to know them before getting started (it certainly doesn’t hurt, though!).

## WordPress setup

We’re not going to cover setting up WordPress in this tutorial, but you should have your own WordPress development environment running locally to work in Vuepress.

The Vuepress team has had the best luck with [Local by Flywheel](https://local.getflywheel.com/), a desktop app that greatly simplifies spinning up and managing local WordPress instances. It’s free to use and integrates very well with the Flywheel hosting service, though it doesn’t require using that service.

If you’re interested in getting things running by hand, you could try [XAMPP](https://www.apachefriends.org/index.html) or search for another method to set up local WordPress installations.

## Installing Vuepress

We’re assuming that by this point you can:


1. Start up a local WordPress development environment
2. Access your `wp-content/themes` folder
3. Log in to your WordPress admin account.

If you’re not sure about any of those, we highly recommend taking a look at some tutorials and returning when you’re ready.

**Downloading**
[advanced] If you’re comfortable with git and Github, you can clone the `basic` branch of https://github.com/funkhaus/vuepress to your `wp-content/themes` folder and skip ahead to “Plugins.” [/advanced]

Vuepress is available [here](https://github.com/funkhaus/vuepress/archive/basic.zip) as a .zip file - go ahead and download that first.

[advanced] We’re linking to the `basic` branch of the Vuepress repo, which has only the structure necessary to get Vuepress up and running. The `master` branch is much more fully-featured, but contains a few in-house conventions for Funkhaus, the company behind Vuepress. The `basic` branch is a great place to start if you’re interested in learning the basics or have your own setup in mind. [/advanced]

When it’s ready, unzip into your `wp-content/themes` folder:


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1520626010001_Screen+Shot+2018-03-09+at+3.06.29+PM.png)


Then head to `http://your-site.local/wp-admin/themes.php` in your web browser (we’ll be omitting the `http://your-site.local` from here on) and activate the new theme:


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1520626156880_Screen+Shot+2018-03-09+at+3.08.30+PM.png)


When your theme is activated, Vuepress will prompt you to install a new plugin:

![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1520627733999_Screen+Shot+2018-03-09+at+3.34.59+PM.png)


Click on “Begin Installing Plugin” to continue.

**Plugins**

This notification is Vuepress’s way of prompting you to automatically download and install [Rest-Easy](https://github.com/funkhaus/rest-easy) (also built by Funkhaus).

[core-concept] **Rest-Easy is necessary for Vuepress to work.** It converts WordPress data - posts, menus, media, etc. - into JSON data, which Vue uses to build its front-end. It’s not necessary to understand everything about how it works to use it, but it’s helpful to know that Rest-Easy is the link between the two halves of Vuepress, Vue and WordPress. [/core-concept]

[advanced] **Why not just use the WordPress REST API?** ****A few reasons:

- Rest-Easy responses are more customizable and compact than WP REST API responses are, and come with a lot of standard information (like related posts, featured images, etc) built in. 
- Rest-Easy also helps keep frontend JS completely separate from server logic - you’ll just about never need to worry about post IDs in Vuepress, for example. 
- Rest-Easy will end up making fewer requests in most cases than the WordPress REST API, easing load times and improving user experience. 

[/advanced]

Advance through the installation of Rest-Easy by installing and activating the plugin.

![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1520627836809_Screen+Shot+2018-03-09+at+3.35.55+PM.png)
![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1520627836831_Screen+Shot+2018-03-09+at+3.36.05+PM.png)
![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1520627836844_Screen+Shot+2018-03-09+at+3.36.17+PM.png)

![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1520627862319_Screen+Shot+2018-03-09+at+3.37.30+PM.png)


Next, let’s set up a front page so we can welcome our users.

**The Front Page**
[advanced] If you already know how to (a) set up a front page and (b) change permalinks to just use the post name in WordPress, do so and skip to the next section. [/advanced]

Head to `/wp-admin/options-reading.php` to select your own front page:

![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1520628115077_Screen+Shot+2018-03-09+at+3.41.40+PM.png)


Select the premade “Sample Page” for your Homepage, then click “Save Changes.”

Finally, let’s make sure the rest of the page links will work correctly.

**Permalinks**

Head to `wp-admin/options-permalink.php` and set your permalinks to “Custom Structure,” then click the `%post_id%`  and `%postname%` tags:

![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1522272878203_Screen+Shot+2018-03-28+at+5.34.20+PM.png)


Save this new structure to set up our permalinks to use the name of the post or page, which is necessary to use the Vue router.

That’s it for the back-end! Let’s continue to the front-end.


## Vuepress Front-End

If you navigate to your current site, you’ll just see an empty page. Let’s fix that.

Open up the Vuepress theme folder in your editor of choice. You should see something like this:


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1520628343173_Screen+Shot+2018-03-09+at+3.45.30+PM.png)


Don’t worry if the file names and directories aren’t exactly the same - we’re using Vuepress Basic 1.1.5, so yours might look a little different. The main thing to note is the **src** folder.

[core-concept] **Your Vue app lives in the src folder, so you’ll be spending most of your time there when you develop in Vuepress.** [/core-concept]

The contents of `src` will look something like this:

![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1520628541703_Screen+Shot+2018-03-09+at+3.48.31+PM.png)


[core-concept] **Vuepress relies on single-file .vue components to run.** If you’re not familiar with .vue components, take a look at [the documentation](https://vuejs.org/v2/guide/single-file-components.html) and come back when you’re more acquainted with them. [/core-concept]

Let’s jump in and make something that we can see!

**Working in Vue**
Open up `src/templates/Default.vue`. You’ll see something like this:


    <template>
    
      <main class="content fallback">
    
      </main>
    
    </template>

[core-concept] `**src/templates/Default.vue**` **is the standard fallback for any Vuepress page.** If the current URL doesn’t match anything in the router, Vuepress will display this template. (We’ll get more into the router later.) [/core-concept]

Let’s add some WordPress content. Copy and paste the following in between the `main` tags:


    <div v-html="$store.state.loop[0].content"/>

When you’ve done that, open up a Terminal or Command Prompt window and navigate to your Vuepress installation folder. If you’re not sure how to do that, you can look [here](https://www.macworld.com/article/2042378/master-the-command-line-navigating-files-and-folders.html) for Mac and [here](https://www.digitalcitizen.life/command-prompt-how-use-basic-commands) for Windows. A sample command on Mac might look like:


    cd ~/LocalSites/vuepress-docs/wp-content/themes/vuepress

After that, in the same Terminal/Command Prompt window, run `npm install` to perform a one-time install of Vuepress dependencies, and when that’s complete, `npm run dev` to build your current code and watch for changes. (If you don’t have Node or NPM installed, you can find them rolled into one package [here](https://nodejs.org/en/).)

When the dev build finishes, navigate to your front page and take a look at the content:


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1520629155916_Screen+Shot+2018-03-09+at+3.58.59+PM.png)


This is the actual content from WordPress, served to the user as a Vue app! When you make an update to a page or post, you’ll see the change reflected right away in Vue. Later on, you’ll be able to work with media, menus, custom meta fields, post types, and more.

**WordPress Data**
For now, though, let’s open up the Vue Devtools (if you haven’t installed them yet, [go do so now](https://github.com/vuejs/vue-devtools#installation)!) and take a look at the Vuex state.

[core-concept] If you’re not already familiar with it, **Vuex** **is a Vue extension that creates a global state storage system for your app.** If that doesn’t make sense right now, don’t worry about it - just know that your WordPress data lives in the Vuex “store,” and that you can access that data from any component in your app with `this.$store.state`. [/core-concept]


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1520629861838_Screen+Shot+2018-03-09+at+4.10.38+PM.png)


This is a lot of information to take in, so let’s focus on how we got our content to display earlier: `**$store.state.loop**`**.**

![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1522273171992_image_preview+copy.png)


**The Loop**
If you’re a WordPress developer, you’re probably familiar with The Loop. If not, the main takeaway is that **in WordPress, The Loop is the array of posts returned by querying a given URL.**

For individual pages, this means that The Loop will be one item long - the single post that the given URL represents. For archive or category URLs, though, The Loop can be several items long, letting WordPress list out blog posts, articles in a category, and so on.

[core-concept] **The Loop in WordPress is the exact same thing as** `**$store.state.loop**` **in Vuepress.** Wherever you would iterate through a series of posts in The Loop in WordPress, you can do the same thing with the data in `$store.state.loop` in Vuepress. [/core-concept]

Remember how we set our `v-html` to `$store.state.loop[0].content` earlier? You now know that `$store.state.loop[0]` just refers to the first post in The Loop. You could pick another post in The Loop with another index:

`$store.state.loop[index]`

or iterate through available posts:

`for (let post of $store.state.loop) { … }`

**A Single Post**
Let’s take a look at one post object stored in The Loop. This is `$store.state.loop[0]` expanded:


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1520630443571_Screen+Shot+2018-03-09+at+4.20.29+PM.png)


This might look dense, but it’s simply a WordPress post serialized in JSON form, thanks to Rest-Easy. Setting `v-html` to `$store.state.loop[0].content` just means that we’re using the `content` field of the first entry in The Loop.

You can take a look at the [Rest-Easy documentation](https://github.com/funkhaus/Rest-Easy) to see a reference of what else is included in a serialized WordPress post, but for now, let’s make a new template using some of this data.

## Templating in Vuepress

Head back to `src/templates` and create a new file called `AboutUs.vue`. Paste the following content into the file:


    <template>
    
      <main class="about-us">
      
        <h2 v-html="post.title"/>
        <article v-html="post.content"/>
        <router-link to="/">Home</router-link>
        
      </main>
      
    </template>
    
    <script>
    export default {
      computed: {
        post(){
          return this.$store.state.loop[0]
        }
      }
    }
    </script>

(Remember that since we’re using .vue templates, we can use self-closing tags anywhere we’d like.)

Run `npm run dev` if you’re not already (if you started it earlier, it should still be running).

What did we just do? We made a new template in Vue, one that lists out a title, the content of the post, and a link to the home page. We can’t see it in action quite yet - that’ll come in the next step - because we need to answer one important question first:

[core-concept] **How does Vuepress know to compile this template?** If you’ve built with a Webpack setup like Vuepress uses, you may be wondering how this template is included in the build. Even if you haven’t worked with Webpack before, the answer is important to know: **Vuepress automatically includes everything in the** `**src/templates**` **directory in its final build.** You can split out and import components anywhere else you’d like, but if you want to make sure a template is included and routable, place it in `src/teampltes` . [/core-concept]

[advanced] **Why auto-include the contents of** `**src/templates**`**?** We’ll get into some advanced uses of the Vue router later on, and in order to support those uses, we need to be able to dynamically require and bundle components. Making the `src/templates` directory the target for automatically-included components fits that need perfectly, all while still making sense for sites that don’t need advanced router capabilities. [/advanced]

We’ve made the Vue template, which is fine - but how can a WordPress admin use it?

**Selectable Templates**
We’re going to dip into another section of Vuepress: the `functions` directory.

Open up `functions/custom-vuepress-templates.php`. You should see a single function returning an array that looks like this:


    return array(
        'Default'
    );

This array represents all the Vue templates that a WordPress admin can select for a page. Let’s add our new template so that we can use it!

Modify the array so that it looks like this:


    return array(
        'Default',
        'AboutUs'
    );

Save, exit, and return to your WordPress back-end. Create a new page - you can call it anything you’d like, but let’s call it “About” - and select “AboutUs” in the “Vuepress Template” drop-down below the content field:


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1520864804728_Screen+Shot+2018-03-12+at+10.26.29+AM.png)


Enter some filler content and hit “Publish” in the upper right-hand corner. Then head to `/about`, where you should see something like this:


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1520864778069_Screen+Shot+2018-03-12+at+10.26.05+AM.png)


Even though the only text we entered on the page was “Filler Content,” we’ve got the Vue template automatically rendering the page title, content, and a hardcoded link back to the front page!

[core-concept] **The array in** `**functions/custom-vuepress-templates.php**` **lists all templates that a WordPress admin can select when building a page. The template names must match the name of the** `**.vue**` **file in** `**src/templates**`. For example, this array in `custom-vuepress-templates`:


    return array(
        'Default',
        'MyFirstTemplate',
        'AnotherTemplate'
    );

would require that `src/templates` contained `MyFirstTemplate.vue` and `AnotherTemplate.vue` to run correctly.

**You should also leave the ‘Default’ entry in the array of custom templates.** This gives the admin the chance to switch back to a default template if they need to. [/core-concept]


# Post Archives

You’ve now got the ability to create and use selectable templates on pages, but what if you want to make use of archives, categories, and other core WordPress features?

(If you’re not familiar with these features, the important thing to know is that **WordPress allows in-depth organization of posts using tags, categories, and more**. Any page that lists out multiple posts is called an “Archive” page, and since there are many ways to organize WordPress posts, there are many possible archive types. You can search “WordPress categories” or “WordPress archives” to find out more.)

Let’s cover three cases for archives:


1. An archive page that lists all posts,
2. An archive page that lists posts in a specific category, and
3. An archive page for a custom post type.


## Archive for All Posts

We’re going to start out by learning how to create a News page - one that lists out all the posts on your site. The exciting part here is that you already know how to do this!

Let’s start off by creating a new template in `src/templates` called `NewsPage.vue`. Paste this content into the template:


    <template>
        <main class="news-page">
            <h2>Posts</h2>
    
            <ul>
                <li v-for="(post, i) in posts" :key="i">{{ post.title }}</li>
            </ul>
        </main>
    </template>
    
    <script>
    
    export default {
        computed: {
            posts(){
                return _get(this.$store, 'state.loop', [])
            }
        }
    }
    
    </script>

Three important points in this template:


1. We’re using Vue’s `v-for` directive to loop through all posts in the Loop. Make sure to [read up on it](https://vuejs.org/v2/guide/list.html) if you’re not familiar - it’s a huge time-saver when templating in Vue!
2. We’re giving each `li` a `key` attribute equal to the current loop count. This is recommended by Vue (see [documentation](https://vuejs.org/v2/guide/list.html#key)) to ensure that the list renders correctly.
3. We’re using a Vuepress convention, `_get`, in the computed `posts` property.

[core-concept] `**_get**` **is a Vuepress shortcut to Lodash’s** `**get**` **method.** Documentation on that method is available [here](https://lodash.com/docs/4.17.4#get), but here’s the short version:

`_get` will search the first parameter (in this case, `this.$store`) for the property given in string form in the second parameter (in this case, `'``state.loop``'`). 

Our example function, therefore, is looking for `this.$store.state.loop`. If it fails anywhere along the chain - if `state` or `loop` are undefined, in our example - it will return the third parameter (in this case, an empty array). [/core-concept]

[advanced] **Why add in this shortcut by default?** A couple reasons:


- We’ve found ourselves `import`ing `lodash/get` in almost every template we’ve ever built in Vuepress, since we wanted a safe way to set default values if we’re still waiting for data to come back from the server. Adding that extra `import` at the top of almost every template was a pain!
- Vuepress requires several long names to retrieve data (it’s not uncommon to see a value referencing `this.$store.state.loop[0].title`, for example), and building those checks would take far too long without `_get`. [/advanced]

Now that we’ve got the template created (and compiled - remember to run `npm run dev` if you’re not already doing so!), let’s make it selectable in `functions/custom-vuepress-templates.php` by adding `NewsPage` to the array:


    return array(
        'Default',
        'AboutUs',
        'NewsPage'
    );

Save this updated file and let’s head to WordPress!

**Setting a Page for Posts**
In the WordPress back-end, let’s create a new page called “News.” Click “Add New Page,” title the page “News,” and click “Publish.”


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1521215749952_Screen+Shot+2018-03-16+at+11.55.26+AM.png)


Next, head to `/wp-admin/options-reading.php`, just like you did when selecting the front page, and select “News” under “Posts page.”


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1521215843224_Screen+Shot+2018-03-16+at+11.57.10+AM.png)


Save your changes and head back to the Pages list. You should see something like this:


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1521215897953_Screen+Shot+2018-03-16+at+11.58.06+AM.png)


Click on that “Edit”, then select the `NewsPage` template under `Vuepress Template`:

![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1521217036631_Screen+Shot+2018-03-16+at+12.16.50+PM.png)


Update the page and visit it! You should see something like this:

![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1521217087102_Screen+Shot+2018-03-16+at+12.17.57+PM.png)


Looking good so far! Head to the back-end and create a couple new posts - we’ll call ours “A second post” and “This is my third post!”:

![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1521217197361_Screen+Shot+2018-03-16+at+12.19.44+PM.png)


Go back to the news page on your site and you’ll see the updated list:


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1521217248106_Screen+Shot+2018-03-16+at+12.19.08+PM.png)


We’ve now made an archive page that will list all posts, using WordPress’s built-in “page for posts” option. But what if we want to control how a category page renders?


## Category Archive

First, let’s add a couple categories and attach them to our current posts.

Click on “Categories” under “Posts” on the left menu, then add two new categories: one called “Software” and one called “Sports.”

![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1521217441821_Screen+Shot+2018-03-16+at+12.23.47+PM.png)


Now, let’s head back to our posts list. Edit each post, adding both categories to one and one category to each of the others (and let’s uncheck Uncategorized, the default designation for posts):


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1521217544368_Screen+Shot+2018-03-16+at+12.25.29+PM.png)


I’m also changing the title of my posts to make their categorization more obvious, which you don’t need to do:


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1521220581448_Screen+Shot+2018-03-16+at+1.15.33+PM.png)


Next, let’s create a quick Vue template to serve as the category archive.

Create a file called `CategoryArchive.vue` in `src/templates`, then paste the following content into it:


    <template>
        <main class="category-archive">
            <h2>Posts in the category <em>{{ category }}</em></h2>
    
            <ul>
                <li v-for="(post, i) in posts" :key="i">{{ post.title }}</li>
            </ul>
        </main>
    </template>
    
    <script>
    
    export default {
        computed: {
            category(){
                return _get(this.$route, 'params.categoryName', '')
            },
            posts(){
                return _get(this.$store, 'state.loop', [])
            }
        }
    }
    
    </script>

Note that we’re using `_get` just like we did before - the only thing that’s new here is referencing `this.$route.params.categoryName`, which we’ll cover later on.  `npm run dev` if you’re not doing so already to add this template to the build. 

**The Vuepress Router**
We can’t create a page and set it as the default category archive page like we did in the previous section - WordPress doesn’t let you do that. We’ll need to dip into the Vuepress router, located in `functions/router.php`, for this purpose.

[core-concept] **The Vuepress router is simply a Vue router constructed in PHP.** If that doesn’t make sense yet, don’t worry - we’ll cover more specifics in a moment. [/core-concept]

Let’s open up `functions/router.php`. You’ll see a relatively complicated file here, but don’t worry  about the details for now - the only section we need to worry about for manual routing is the `$programmed_routes` array. As of `basic` 1.1.5, it looks like this:


    $programmed_routes = array(
    
        // Your custom routes go here.
        // If a custom route is defined for a specific post, it will override any entry in this array.
    
        // Per-site
        // '/path'                              => 'VueComponent',
        // '/path/:var'                         => 'ComponentWithVar'
        // '/path/*/:var'                       => 'WildcardAndVar'
    
        // Probably unchanging
        // ''                                      => 'FrontPage',
        // '/' . $category_base                    => 'Archive',
    
        // Fallback
        '*'                                                => 'Default'
    
    );

Delete the comments so that we end up with this:


    $programmed_routes = array(
        
        // Your new routes here:
    
        // Fallback
        '*'                                                => 'Default'
    );

Let’s add a new route like this:


    $programmed_routes = array(
        
        // Your new routes here:
        '/category/:categoryName' => 'CategoryArchive',
    
        // Fallback
        '*'                                                => 'Default'
    );

What’s going on here?


1. Every key in this array is a string representing a relative URL. Vuepress will check the current URL against all of these keys.
2. When Vuepress finds a key that matches the current URL, it will look for the Vue template with the same name as the corresponding value. For example, if the URL matches `/category/:categoryName`, Vuepress will look for a template called called `CategoryArchive` in `src/templates`.
3. We’re also passing data using the router. While the first `/category/` is looking for a string literally matching `/category/`, `:categoryName` uses the colon to represent a wildcard that will store its value in a parameter called `categoryName`. (Remember when we referenced `$route.params.categoryName` earlier? This is where we define `categoryName`.)

Save this file and head to `/category/software/` on your site. You should see something like:


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1521222670464_Screen+Shot+2018-03-16+at+1.50.57+PM.png)


You’ll see similarly correct results on `/category/sports`!

We’re pulling the category name (in the screenshot above, “*software*”) directly from the URL, then we’re listing the posts in The Loop in the `<ul>` directly below.

**WordPress as the Source of Truth**
Let’s say that we, the WordPress admin, want to change our URLs so categories are stored under `topic`. Now, instead of `my-site.local/category/sports`, the user will go to `my-site.local/topic/sports`. (The word we’re changing is called the “category base” in WordPress terminology - the base path under which all category archive pages exist.)

WordPress gives us this ability right out of the box. Head to Settings > Permalinks on the back-end, then enter `topic` as the “category base:”


![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1521222865903_Screen+Shot+2018-03-16+at+1.54.13+PM.png)


Click “Save changes” and head back to `/topic/software` to check your changes. You’ll see the wrong template - whatever you’ve got as the `src/templates/Default.vue` template! How do we fix this?

[core-concept] **The Vuepress router needs to treat WordPress as the source of truth for URLs.** WordPress offers its users a large amount of control over permalinks, so in order to stay up-to-date with the site’s structure, Vuepress needs to draw from that structure when building out the router. [/core-concept]

Let’s head back to `functions/router.php` and fix this. WordPress stores the category base path in an option called `category_base`, retrievable like this:


    $category_base = get_option('category_base');

We should also include a fallback in case that option isn’t defined - WordPress’s default is `'``category``'`, so that the full definition looks like this:


    $category_base = get_option('category_base');
    if( empty($category_base) ){
            $category_base = 'category';
    }

This is such a common use case that it’s already written into `router.php`! You’ll see those same four lines right at the top of the file, meaning we can use the `$category_base` var without writing in this lines.

With this in mind, let’s head back to our router, which currently looks like this:


    $programmed_routes = array(
        
        // Your new routes here:
        '/category/:categoryName' => 'CategoryArchive',
    
        // Fallback
        '*'                                                => 'Default'
    );

and change the hardcoded `category` name to the correct value:


    $programmed_routes = array(
        
        // Your new routes here:
        '/' . $category_base . '/:categoryName' => 'CategoryArchive',
    
        // Fallback
        '*'                                                => 'Default'
    );

Save this file and head back to `/topic/sports`. You’ll see the correct template once again:

![](https://d2mxuefqeaa7sj.cloudfront.net/s_D854F144C0E9146F5ED937EED5CCDEB1454998743A703338CE83C60DF0C05EAC_1521224347051_Screen+Shot+2018-03-16+at+2.18.55+PM.png)


Now, too, the WordPress admin can change the category base to anything they want without breaking their category archives!

Again, it’s very important to let WordPress tell Vue the correct routing scheme for your site, and `functions/router.php` is the link between WordPress’s permalinks and the Vue router’s routes.

## Archive for Custom Post Types

**TODO**


# Next Steps

So far, you’ve learned:


- How to install Vuepress
- How to define templates for individual pages
- How to define templates for archive pages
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
