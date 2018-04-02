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

Let's keep going to the next common WordPress feature, [post archives](/funkhaus/vuepress/wiki/Archives)!