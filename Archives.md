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

[Advanced Vuepress Tips & Tricks](/funkhaus/vuepress/wiki/Advanced)