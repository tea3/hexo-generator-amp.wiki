## More Settings


- [To customize template](#to-customize-template)
- [Options](#options)

    1. [Google Adsense Option](#1-google-adsense-option)
    2. [Template Option](#2-template-option)
    3. [Google Analytics Option](#3-google-analytics-option)
    4. [Minify Option](#4-minify-option)
    5. [Log & Auto Validation Log Option](#5-log--auto-validation-log-option)
    6. [Cache Option](#6-cache-option)
    7. [Automatically validate AMP HTML option](#7-automatically-validate-amp-html-option)
    8. [Footer Option (authorDetail)](#8-footer-option-authordetail)

- [Front-matter option](#front-matter-option)
- [Supports external services](#supports-external-services)

## Thank you for introduce

- [hexo启用amp - 李阳博客](https://liyang.pro/hexo-enable-amp/)


## To customize template

You can freely cutomize the template([ejs](http://ejs.co/) or [pug](https://pugjs.org/)) and style(CSS or [Stylus](http://stylus-lang.com/) or [Sass](http://sass-lang.com/)).  Please edit template files included in the `/amp-template/` . Also , template directory can change in the `_config.yml`. 

``` yaml
generator_amp:
  templateDir: amp-template                  # Please customize template files included this folder .
  cssFilePath: sample/sample-amp.css         #(optional) Location of css or stylus or sass file to use
  templateFilePath: sample/sample-amp.ejs    #(optional) Location of ejs or pug template file to use
```

`amp-template/sample-amp.ejs` and `amp-template/sample-amp.css` is a very simple template , so please customize it as you like . To customize template , please see [wiki - How to customize css file ?](https://github.com/tea3/hexo-generator-amp/wiki/How-to-customize-css-of-sample-AMP-template-%3F)

 If you have a cool design template please let [me](https://github.com/tea3/hexo-generator-amp/issues) know. I would like to introduce your template in this chapter.

## Options

This plugin can set the following options for more detail. Please edit `_config.yml`.

``` yaml
# hexo-generator-amp
# Advanced Settings of hexo-amp-generator
generator_amp:
  
  
  # 1. Google Adsense option
  substituteGoogle_adsense:                       #(optional)
    data_ad_client: ca-pub-123456789876543        #(optional)
    data_ad_slot:   0123456789                    #(optional)
    layout: responsive                            #(optional)
    width: 300                                    #(optional)
    height: 250                                   #(optional)
    data_ad_slot_matched: 54678901234             #(optional)
    layout_matched: fixed-height                  #(optional)
    # width_matched: 300                          #(optional)
    height_matched: 1221                          #(optional)
  
  
  # 2. Template Option
  templateDir:  amp-template
  assetDistDir: amp-dist
  logo:
    path:   sample/sample-logo.png
    width:  600 # width <= 600px
    height: 60  # width <= 60px
  logo_topImage:                                  #(optional)
    path:   sample/sample-yoursite-logo.png       #(optional)
    width:  1024                                  #(optional)
    height: 400                                   #(optional)
  substituteTitleImage: 
    path:   sample/sample-substituteTitleImage.png
    width:  1024 # width >= 696px
    height: 800
  placeholderImg:                                 #(optional)
    path: sample/sample-placeholder.png

  cssFilePath:      sample/sample-amp.css         #(optional) Location of css or stylus or sass file to use
  templateFilePath: sample/sample-amp.ejs         #(optional) Location of ejs or pug template file to use
  generateAmpPath: :year/:month/:day/:title/amp/  #(optional) Custom AMP HTML Path
  
  
  # # Sample Template's option
  # theme:                                        #(optional) Sample AMP template's option
  #    menu:                                      #(optional) Sample AMP template's menu option
  #      diary: /categories/diary/                #(optional) example menu
  #      archives: /archives                      #(optional) example menu
  #    facebook_app_id: 1234567890                #(optional) api_id is necessary with the facebook's social button.
  #    facebook_admins: 1234567890                #(optional) admins is necessary with the facebook's social button.
  #    share_button:                              #(optional) Share button option
  #      twitter: true                            #(optional) Enable Twitter share button
  #      facebook: true                           #(optional) Enable Facebook share button
  #      google: true                             #(optional) Enable Goolge+ share button
  #      hatena: true                             #(optional) Enable Hatena share button
  #      tumblr: true                             #(optional) Enable Tumblr share button
  #    category_posts: true                       #(optional) Enable category posts
  #    category_posts_detailed: true              #(optional) Enable detailed category posts
  #    latests: true                              #(optional) Enable latests posts
  #    list_limts: 6                              #(optional) This option limit the number of display in the above lists (default:5)
  #    authorLink:                                #(optional) Enable footer profile link
  #      mail_url: https://your-mail-form/
  #      twitter_id: xxx
  #      facebook_id: xxx
  #      youtube_channel: xxx
  #      instagram_id: xxx
  #      github_id: xxxx
  
  
  # 3. Google Analytics Option
  google_analytics: UA-123456789-1                #(optional)
  
  
  # 4. Minify Option
  html_minifier:                                  #(optional)
  
  
  # 5. Display warning Log
  warningLog: true                                #(optional)
  
  
  # 6. Cache Option
  cache: hexo-generator-amp-cached.json           #(optional) Enable cache (Improve generation speed)
  # onlyForDeploy: false                          #(optional) #Deprecated <= v1.0.3
  
  
  # 7. Automatically validate AMP HTML
  validateAMP: true                               #(optional)


# 8. Footer Option (authorDetail)
authorDetail:
  authorReading: Your name description            #(optional)
  avatar:                                         #(optional)
    path:   sample/sample-avator.png              #(optional)
    width:  150                                   #(optional)
    height: 150                                   #(optional)
  description: Self introduction                  #(optional)
copyright_notice: The footer copyright notice     #(optional)
```


Option can use as follows.

---

### 1. Google Adsense Option

If an advertisement is found in an article, it will be converted to AMP specification.

Adout Google Adsense , please see [Create an AMP ad unit](https://support.google.com/adsense/answer/7183212?hl=en) and [Matched content](https://support.google.com/adsense/answer/6111336?hl=en) for the details.

| option | description |
| :---: | :--- |
| data_ad_client | substitute `data-ad-client` |

#### Adsense unit option

This setting can set the option about Google Adsense unit. Adout Google Adsense , please see [Create an AMP ad unit](https://support.google.com/adsense/answer/7183212?hl=en) for the details.

| option | description |
| :---: | :--- |
| data_ad_slot | substitute `data-ad-slot` |
| layout | adsense unit's `layout` |
| width | adsense unit's `width` |
| height | adsense unit's `height` |

#### Adsense Matched content unit option

This setting can set the option about Google Adsense Matched content unit. Adout Google Adsense Matched content , please see [Matched content](https://support.google.com/adsense/answer/6111336?hl=en) for the details.

| option | description |
| :---: | :--- |
| data_ad_slot_matched | Matched content unit's `data-ad-slot`  |
| layout_matched | Matched content unit's `layout` |
| width_matched | Matched content unit's `width` |
| height_matched | Matched content unit's `height` |

---

### 2. Template Option

#### templateDir & assetDistDir

| option | description |
| :---: | :--- |
|**templateDir**|File path of a your AMP template files.|
|**assetDistDir**|File path of a your public AMP Assets.|

#### logo

`logo` use for [AMP with structured data](https://developers.google.com/search/docs/data-types/articles) .

| option | description |
| :---: | :--- |
|**path**|File path of a your logo (schema.org logo for AMP) image.|
|**width**|Width of a your logo (schema.org logo for AMP) image. ([width <= 600px](https://developers.google.com/search/docs/data-types/articles#logo-guidelines))|
|**height**|Height of a your logo (schema.org logo for AMP) image. ([height <= 60px](https://developers.google.com/search/docs/data-types/articles#logo-guidelines))|

#### logo_topImage

| option | description |
| :---: | :--- |
|path|File path of a your site logo image.|
|width|Width of a your site logo image.|
|height|Height of a your site logo image.|

#### substituteTitleImage

`substituteTitleImage` use for [AMP with structured data](https://developers.google.com/search/docs/data-types/articles) .

This plugin search automaticaly the information that the AMP carousel need for [structured data](https://developers.google.com/search/docs/data-types/articles)([schema.org/BlogPosting](https://schema.org/BlogPosting)).

However, if an [image that use for schema.org/BlogPosting](https://schema.org/BlogPosting) can not be found in content , this  substitute image is used.

| option | description |
| :---: | :--- |
|**path**|File path of a your substitute title image. (Use this when the image is not in the markdown)|
|**width**|Width of a your substitute title image. ([width >= 696px](https://developers.google.com/search/docs/data-types/articles#article_types))|
|**height**|Height of a your substitute title image.|

#### placeholderImg

This option is the image path used in `<amp-iframe>`'s placeholder. Please see [ampproject/amp-iframe](https://www.ampproject.org/ja/docs/reference/components/amp-iframe) for the detial.

| option | description |
| :---: | :--- |
|**path**| File path of a your placeholder image. |

#### cssFilePath & templateFilePath

| option | description |
| :---: | :--- |
|cssFilePath|File path of a your CSS or [Stylus](http://stylus-lang.com/) or [Sass](http://sass-lang.com/) file for AMP. (e.g. ./sample-amp.css) [It is a validation error if the author stylesheet is larger than 50,000 bytes.](https://github.com/ampproject/amphtml/blob/master/spec/amp-html-format.md#maximum-size)|
|templateFilePath|File path of a your template file ([ejs](http://ejs.co/) or [pug](https://pugjs.org/)) for AMP. (e.g. ./sample-amp.ejs)|

#### generateAmpPath

If you want to change the path of generate amp files , please set the this option. This option can be describe like [Permalinks](https://hexo.io/docs/permalinks.html).

| option | description |
| :---: | :--- |
|**generateAmpPath**| path of generate amp (default:`./your-posts-parmalink/amp/index.html`) |

To use [hexo-abbrlink](https://github.com/Rozbo/hexo-abbrlink) , Please read the following link.

- [issue #36 fix permalink bug](https://github.com/tea3/hexo-generator-amp/pull/36#issuecomment-370333275)

#### theme.menu

This option allows you to specify which menus can be used with the sample theme (`sample-amp.ejs`). Please set the menu name and path.

Also , `theme.facebook_app_id` and `theme.facebook_admins` is necessary with the facebook's social button. Please see the follow how to create facebook app id.

[https://developers.facebook.com/docs/apps/register](https://developers.facebook.com/docs/apps/register)

#### theme.authorLink

This option allows you to specify which social links can be used with the sample theme (`sample-amp.ejs`). Please set the social id.


---

### 3. Google Analytics Option

| option | description |
| :---: | :--- |
|google_analytics|Your google analytics tracking ID.|


---

### 4. Minify Option

| option | description |
| :---: | :--- |
|html_minifier|Enabled html_minifier. Please see [kangax/html-minifier](https://github.com/kangax/html-minifier) for the details.|

---

### 5. Log & Auto Validation Log Option 

| option | description |
| :---: | :--- |
|warningLog| Enabled warnings and AMP HTML Validation . |

---

### 6. Cache Option

This option improves the generation speed. Old articles will not be generated AMP HTML again and skip AMP HTML Validation . Old articles will use cache.

| option | description |
| :---: | :--- |
|cache| Enabled cache |

---

### 7. Automatically Validate AMP HTML option

To AMP HTML validate automatically, please set true. Please see [Validate AMP HTML](https://github.com/tea3/hexo-generator-amp#4-validate-amp-html) for more detail.

| option | description |
| :---: | :--- |
| validateAMP | Enable AMP HTML validate automatically |


#### About general validation method

This plugin generated the AMP HTML. Output file path is `./your-posts-parmalink/amp/`. Next , you should validate AMP HTML with the following procedure.

1. Please open your AMP HTML page in [Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools/).
2. The Chrome DevTools console can check for AMP HTML. please Append `http://localhost:4000/your-posts-parmalink/amp/#development=1` to the URL. Please see below for the details.

> Accelerated Mobile Pages Project - [Validate AMP Pages](https://www.ampproject.org/docs/guides/validate.html)

> How to validate AMP - [my blog](https://photo-tea.com/p/how-to-validate-amp/) (Japanese)


#### Internal validation (Automatically validate AMP HTML)

This plugin can validate without being conscious AMP HTML automatically by [amphtml-validator ( AMP HTML validator command line tool )](https://www.npmjs.com/package/amphtml-validator).

To use Internal Validation , please change the `validateAMP: true`. 

``` yaml
# Please edit _config.yml.
generator_amp:
  validateAMP: true   # To AMP HTML validate automatically, please set true.
```

For example , when occur the AMP validation error , this plugin displaying following error message .

![ValidationAmp](https://github.com/tea3/hexo-generator-amp/blob/master/src/img/ampvalid.png)

The content of the message is the same as [AMP Validator](https://validator.ampproject.org/) .

---

### 8. Footer Option (authorDetail)

This option use for sample template for AMP HTML.

#### authorReading

| option | description |
| :---: | :--- |
|authorReading|Your name description.|

#### avatar

| option | description |
| :---: | :--- |
|path|File path of a your avator image.|
|width|Width of a your avator image.|
|height|Height of a your avator image.|

#### description

| option | description |
| :---: | :--- |
|description|Self introduction.|

#### copyright_notice

| option | description |
| :---: | :--- |
|copyright_notice|The footer copyright notice.|


---

## Front-matter option.

This plugin search automaticaly the information that the AMP carousel need for [structured data](https://developers.google.com/search/docs/data-types/articles)([schema.org/BlogPosting](https://schema.org/BlogPosting))

But you can also specify information for each article.

### ampSettings.titleImage.path (optional)

You can choose URL of [image in BlogPosting(schema.org)](https://schema.org/BlogPosting) on a per post. If post is not contain this option , this plugin search the first image's URL from the content.

For example : `hello-world.md` , Please set the following options.

``` markdown
---
title: Hello World
ampSettings: 
 titleImage:
   path: titleImage-on-the-local-folder.png
---

Welcome to [Hexo](https://hexo.io/)! This is your very first post. 
...

```

---

## Supports external services

Supports the following external services.

- [Twitter (amp-twitter)](https://www.ampproject.org/pt_br/docs/reference/components/amp-twitter) for [hexo-tag-twitter](https://github.com/tea3/hexo-tag-twitter)
- [Youtube (amp-youtube)](https://www.ampproject.org/docs/reference/components/amp-youtube)
- [Vimeo (amp-vimeo)](https://www.ampproject.org/docs/reference/components/amp-vimeo)
- [Instagram (amp-instagram)](https://www.ampproject.org/ja/docs/reference/components/amp-instagram) for [hexo-tag-instagram](https://github.com/tea3/hexo-tag-instagram)
- [Google Adsense (amp-ad)](https://www.ampproject.org/docs/reference/components/amp-ad)
- [Valuecommerce (amp-ad)](https://www.valuecommerce.ne.jp/) 
- [Sound Cloud (amp-soundcloud)](https://www.ampproject.org/docs/reference/components/amp-soundcloud) for [hexo-tag-soundcloud](https://github.com/tea3/hexo-tag-soundcloud)

In addition to the above, the embedded `<iframe>` tag is converted to [amp-iframe](https://www.ampproject.org/docs/guides/iframes) tag.

If you want to supports other services , please [add new filter](https://github.com/tea3/hexo-generator-amp/tree/master/lib/filter) and [give me pull request](https://github.com/tea3/hexo-generator-amp/pulls) .

