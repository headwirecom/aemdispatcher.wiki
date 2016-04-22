This entry will cover the basics on how to use the Browser's language settings to select the homepage of a multi-language AEM site when the user visits the domain default or project landing page.

### Requirements

1. Apache and Dispatcher is setup
2. Multi-language AEM site

In here the language is provide as two-character language code through the **HTTP Header Accept-Lanaguge**. The configuration is done against the out-of-the-box **Geometrixx** site that has sub nodes that matches the language code (/content/geomtrixx/en, /content/geomterixx/fr etc). These sub nodes (en, fr, de etc) are labeled as **language nodes** as they are the root nodes of the multi-language site.

### Map Language

This mapping works for a user requesting the landing page by either the default path or the root landing page. Afterwards it is up to the AEM configuration to handle shortened paths (ETC Mapping / Link Rewriting).

#### Rewrite Map

In order to provide a flexible solution we use a **Rewrite Map** text file. The key contains the language taken from the **Accept-Language** header. The value is the target node in the multi-language site. If you for example have a node called **deutsch** then your mapping would be **de deutsch**. For Geometrixx the language and node are the same.

	#
	# Language Mapping for Browser Language to AEM language node
	#
	# Key: language code of the Accept Language of the supported browsers
	# Value: node name of the language inside AEM
	#
	de de
	fr fr
	es es
	it it
	ja ja
	zh zh

**Attention**: only list nodes that are available in your site.

**Note**: if you have multiple languages that point to the same node then add multiple entries.

With that mapping we can support any type of language codes and any name / relative path of language nodes.

#### Rewrite Setup

We need to prepare the Rewrite Engine to make it work. You can use something like this:

	# Set log level high during development / debugging and then turn it down to whatever is appropriate
	LogLevel rewrite:trace6
	
	# Start Rewrite Engine
	RewriteEngine On

#### Rewrites

First we need to define the Rewrite Map:
	
	# Rewrite Map for the Language to Node map. The 'txt:' indicates that this is a text
	# based rewrite map. The path afterwards is the path to the map file.
	RewriteMap languagemap "txt:/etc/apache2/mpc/language-based-dispatcher/language-based-map.txt"

Then we rewrite the landing page for Geometrixx:

	# Handle root landing page
	#
	# The Rewrite Cond(ition) is looking for the Accept-Lanague header and if found takes the first
	# two character which most likely will be the desired language.
	RewriteCond %{HTTP:Accept-Language} ^(..).*$ [NC]
	# The 2nd part of the map (|en}) is the default value if no mapping is found (no or unknown language)
	RewriteRule "^/geometrixx.html$" "/content/geometrixx/${languagemap:%1|en}.html" [PT]

**Attention**: The ^(..).*$ will take the first two character assuming that this is the desired language. In case you need to have more advanced needs then you probably want to take the entire language section (^(.*)) and then use the **prg** Rewrite Map which allows to run scripts instead of a text map. For more info have a look at the [Apache Rewrite Map page](https://httpd.apache.org/docs/current/rewrite/rewritemap.html).

**Attention**: The |en in the Rewrite Rule (${languagemap:%1|en}) is the default value if not mapping is found. If must be the default node name (here: en).

Now we also need to rewrite the default path:

	# Handle Default path (/)
	RewriteCond %{HTTP:Accept-Language} ^(..).*$ [NC]
	RewriteRule "^/$" "/content/geometrixx/${languagemap:%1|en}.html" [PT]

#### Tests

Both path: **http://\<yourdomain>/** and **http://\<yourdomain>/geometrixx.hml** will resolve to the language site of your browser. So without any ETC Mapping or Link Rewriting a German user should be redirected to http://\<yourdomain>/content/geomtrixx/de.html either way.

### Use a Cookie to Override Browser Settings

Here we use a cookie (aemlanguage) that is if available used to define the language instead of the browser's settings. This cookie is not provide by AEM but set ahead of the user using it.

The following Rewrite Condition expects that the cookie contains the node name of the language.

	RewriteCond %{HTTP_COOKIE} aemlanguage=(.*) [NC]
	RewriteRule "^/geometrixx.html$" "/content/geometrixx/%1.html" [PT]
	RewriteCond %{HTTP_COOKIE} aemlanguage=(.*) [NC]
	RewriteRule "^/$" "/content/geometrixx/%1.html" [PT]

**Attention**: this part has to be added **ahead** of the browser's language based handling in order to override it.

**Note**: the cookie name is not set by AEM or related to AEM so it can be any name desired as long as its value is the language node name.

#### Use the Rewrite Map

Instead of having the node name in the cookie we could use the same approach as above and have the language in the cookie. Then we can use the same Rewrite Map rules:

	RewriteCond %{HTTP_COOKIE} aemlanguage=(.*) [NC]
	RewriteRule "^/geometrixx.html$" "/content/geometrixx/${languagemap:%1|en}.html" [PT]
	RewriteCond %{HTTP_COOKIE} aemlanguage=(.*) [NC]
	RewriteRule "^/$" "/content/geometrixx/${languagemap:%1|en}.html" [PT]

**Attention**: in this example the cookie contains the **language** used as key in the Rewrite Map and not the language node name as before.

**Note**: the default value of the map will make sure that a page is shown even if no map is found. That said if there is a cookie then the browser language will not be used even if no mapping is found.

#### Fallbacks

In case there is not language cookie or browser language set the / or /geometrixx.html would fail. For that we added a default mapping:


	# Handle No Accept Language
	RewriteRule "^/geometrixx.html$" "/content/geometrixx/en.html" [PT]
	RewriteRule "^/$" "/content/geometrixx/en.html" [PT]

With that we can also handle this unlikely case to ensure that the page is still accessible.