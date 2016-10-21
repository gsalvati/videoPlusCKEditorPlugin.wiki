# **Installation**
1. Copying the files1. 
Extract the contents of the zip in you plugins directory, so it ends up like this
<pre>
`ckeditor\`
	`...`
	`images\`
	`lang\`
	`plugins\`
		`...`
		`videoPlus\`
			`plugin.js`
			`dialogs\`
				`video.js`
			`docs\`
				`install.html`
			`images\`
				`icon.png`
				`placeholder.png`
		`...`
	`skins\`
	`themes\`
</pre>

2. Adding it to CKEditor
Now add the plugin in your config.js or custom js configuration file: config.extraPlugins='videoPlus'; 
3. Add it to your toolbar
In your toolbar configuration, add a new 'Video' item in the place where you want the button to show up.
4. Configure server browser for video
You can use the config.filebrowserVideoBrowseUrl entry to specify a url so the file browser shows just video elements (as long as your configure properly your file browser).