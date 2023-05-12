<h1>NAME</h1>
<p>ytfzf - search and play videos</p>
<h1>SYNOPSIS</h1>
<p><strong>ytfzf</strong> [<em>options</em>] [<em>search-query</em>]</p>
<p><strong>ytfzf</strong> [<em>options</em>] -</p>
<h1>DESCRIPTION</h1>
<p><strong>ytfzf</strong> is a POSIX script that helps you find videos
from Youtube, Peertube or Odysee (without API) and opens/downloads them
using mpv/youtube-dl.</p>
<h1>SEARCH OPERATORS</h1>
<p>Search operators are special search queries.</p>
<p>Standard search operators include:</p>
<blockquote>
<dl>
<dt><em>:help</em></dt>
<dd>
<p>Prints a possibly brief description of how to use the scraper.</p>
</dd>
</dl>
</blockquote>
<p>Addon scrapers may have more or less search operators</p>
<h1>SHORTCUTS</h1>
<p>These shortcuts will apply in any menu that supports it.<br />
The only menu that currently supports it is fzf.<br />
Shortcuts starting with alt, will exit the menu, shortcuts starting with
ctrl will not.<br />
To change any of the defaults set the corresponding variable in your
configuration file.</p>
<dl>
<dt><strong>download</strong></dt>
<dd>
<p>alt-d (download_shortcut)</p>
</dd>
<dt><strong>watch video</strong></dt>
<dd>
<p>alt-v (video_shortcut)</p>
</dd>
<dt><strong>audio only</strong></dt>
<dd>
<p>alt-m (audio_shortcut)</p>
</dd>
<dt><strong>detatch</strong></dt>
<dd>
<p>alt-e (detach_shortcut)</p>
</dd>
<dt><strong>print link</strong></dt>
<dd>
<p>alt-l (print_link_shortcut)</p>
</dd>
<dt><strong>show formats</strong></dt>
<dd>
<p>alt-f (show_formats_shortcut)</p>
</dd>
<dt><strong>show all info</strong></dt>
<dd>
<p>alt-i (info_shortcut)</p>
</dd>
<dt><strong>new search</strong></dt>
<dd>
<p>alt-s (search_again_shortcut)</p>
</dd>
<dt><strong>scrape next page</strong></dt>
<dd>
<p>ctrl-p (next_page_action_shortcut)</p>
</dd>
</dl>
<h1>OPTIONS</h1>
<p>Information</p>
<blockquote>
<dl>
<dt><strong>-h</strong>, <strong>--help</strong></dt>
<dd>
<p>Show help text.</p>
</dd>
<dt><strong>--version</strong></dt>
<dd>
<p>Show ytfzf's version.</p>
</dd>
</dl>
</blockquote>
<p>How to play the selected videos.</p>
<blockquote>
<dl>
<dt><strong>-d</strong>, <strong>--download</strong></dt>
<dd>
<p>Download the selected videos. This can also be set in the config file
with <strong>is_download</strong>.</p>
</dd>
<dt><strong>-m</strong>, <strong>--audio-only</strong></dt>
<dd>
<p>Play audio only. This can also be set in the config file with
<strong>is_audio_only</strong>.</p>
</dd>
<dt><strong>-f</strong>, <strong>--formats</strong></dt>
<dd>
<p>Show available formats before proceeding.</p>
</dd>
<dt><strong>--format-selection=<em>screen</em></strong></dt>
<dd>
<p>The format selection screen type to use.</p>
</dd>
</dl>
<blockquote>
<p>Types:</p>
<blockquote>
<dl>
<dt><em>normal</em></dt>
<dd>

</dd>
<dt><em>simple</em></dt>
<dd>

</dd>
</dl>
</blockquote>
</blockquote>
<blockquote>
<p>This can also be set in the config file with
<strong>format_selection_screen</strong>.</p>
</blockquote>
<dl>
<dt><strong>--format-sort=<em>sort</em></strong></dt>
<dd>
<p>The --format-sort to use in ytdl. This can also be set in the config
file with <strong>format_selection_sort</strong>.</p>
</dd>
<dt><strong>--video-pref=pref</strong></dt>
<dd>
<p>Set the ytdl video format to pref. This can also be set in the config
file with <strong>video_pref</strong>.</p>
</dd>
<dt><strong>--audio-pref=pref</strong></dt>
<dd>
<p>Set the ytdl audio format to pref. This can also be set in the config
file with <strong>audio_pref</strong>.</p>
</dd>
<dt><strong>--ytdl-pref=pref</strong></dt>
<dd>
<p>Set the ytdl format to pref. This can also be set in the config file
with <strong>ytdl_pref</strong>.</p>
</dd>
<dt><strong>--detach</strong></dt>
<dd>
<p>Detach the video player from the terminal. This can also be set in
the config file with <strong>is_detach</strong>.</p>
</dd>
<dt><strong>-u</strong>, <strong>--url-handler=handler</strong></dt>
<dd>
<p>The function/program to use as a url handler. This can also be set in
the config file by adding <strong>load_url_handler</strong>
&lt;handler&gt;<strong>.</strong></p>
</dd>
<dt><strong>-I</strong><em> option</em></dt>
<dd>
<p>Instead of playing the selected videos, get information about them in
the selected format. The available options are:</p>
<dl>
<dt><em>L</em>|<em>l</em>|<em>link</em></dt>
<dd>
<p>Prints the URL of the selected videos.</p>
</dd>
<dt><em>VJ</em>|<em>vj</em>|<em>video-json</em></dt>
<dd>
<p>Prints the json of the selected videos.</p>
</dd>
<dt><em>J</em>|<em>j</em>|<em>json</em></dt>
<dd>
<p>Prints the json of all the videos in the search results.</p>
</dd>
<dt><em>F</em>|<em>f</em>|<em>format</em></dt>
<dd>
<p>Prints the video format being used.</p>
</dd>
<dt><em>R</em>|<em>r</em>|<em>raw</em></dt>
<dd>
<p>Prints the data of the selected videos, as appears in the menu.</p>
</dd>
</dl>
</dd>
<dt><strong>-L</strong></dt>
<dd>
<p>Alias for -I L</p>
</dd>
<dt><strong>--info-action=Iaction</strong></dt>
<dd>
<p>The action to do when --info-wait is 1.
<strong>info_wait_action</strong>.</p>
</dd>
<dt><strong>--info-wait=<em>number</em></strong></dt>
<dd>
<p>Whether or not to wait after printing info requested with -I or -L.
This can also be set in the config file with
<strong>info_wait</strong>.</p>
</dd>
</dl>
</blockquote>
<dl>
<dt><strong>--url-handler-opts=opts</strong></dt>
<dd>
<p>Opts to pass to the url handler, by default this will pass extra opts
to mpv. This can also be set in the config file with
<strong>url_handler_opts</strong>.</p>
</dd>
</dl>
<p>Menu options</p>
<blockquote>
<dl>
<dt><strong>-l</strong>, <strong>--loop</strong></dt>
<dd>
<p>Reopen the menu when the video stops playing. This can also be set in
the config file with <strong>is_loop</strong>.</p>
</dd>
<dt><strong>-s</strong>, <strong>--search-again</strong></dt>
<dd>
<p>After closing fzf make another search. This can also be set in the
config file with <strong>search_again</strong>.</p>
</dd>
<dt><strong>-t</strong>, <strong>--show-thumbnails</strong></dt>
<dd>
<p>Show thumbnails. Doesn't work with <strong>-D</strong> or
<strong>-H</strong>. This can also be set in the config file with
<strong>show_thumbnails</strong>.</p>
</dd>
<dt><strong>--async-thumbnails</strong></dt>
<dd>
<p>Whether or not to download thumbnails asynchronously.<br />
Downloading asynchronously will open the menu before all thumbnails are
downloaded. This can also be set in the config file with
<strong>async_thumbnails</strong>.</p>
</dd>
<dt><strong>--skip-thumb-download</strong></dt>
<dd>
<p>Whether or not to skip the thumbnail download. This is used if you
want to not have thumbnails, or use custom thumbnails in
$YTFZF_CUSTOM_THUMBNAILS_DIR.<br />
For more info see CUSTOM THUMBNAILS in ytfzf(5)<br />
This can also be set in the config file with
<strong>skip_thumb_download</strong>.</p>
</dd>
<dt><strong>--notify-playing</strong></dt>
<dd>
<p>Show notifications when a video is about to be played, and other
notifications relating to playing videos. This can also be set in the
config file with <strong>notify_playing</strong>.</p>
</dd>
<dt><strong>--preview-side=side</strong></dt>
<dd>
<p>The preview side in fzf.<br />
Options:</p>
<dl>
<dt><em>left</em></dt>
<dd>

</dd>
<dt><em>right</em></dt>
<dd>

</dd>
<dt><em>up</em></dt>
<dd>

</dd>
<dt><em>down</em></dt>
<dd>

</dd>
</dl>
</dd>
</dl>
<p>This can also be changed in the config file with
<strong>fzf_preview_side</strong>.</p>
<dl>
<dt><strong>-T</strong>, <strong>--thumb-viewer=program</strong></dt>
<dd>
<p>Use program for displaying thumbnails.<br />
Built-in programs:</p>
<dl>
<dt><em>chafa,</em>chafa-16,<em>chafa-tty</em></dt>
<dd>
<p>chafa, chafa with 16 colors, chafa with 4 colors.</p>
</dd>
<dt><em>catimg,</em>catimg-256</dt>
<dd>
<p>catimg, catimg with 256 colors.</p>
</dd>
<dt><em>imv</em></dt>
<dd>
<p>Good with tiling window managers.</p>
</dd>
<dt><em>mpv</em></dt>
<dd>
<p>Similar to imv.</p>
</dd>
<dt><em>swayimg</em></dt>
<dd>
<p>Only works on the sway wayland compositor.</p>
</dd>
<dt><em>swayimg-hyprland</em></dt>
<dd>
<p>Only works on the hyprland compositor. Uses swayimg to render an
image.</p>
</dd>
<dt><em>&lt;custom&gt;</em></dt>
<dd>
<p>Additional viewers can be put into $YTFZF_THUMBNAIL_VIEWERS_DIR.</p>
</dd>
</dl>
</dd>
</dl>
<p>This can also be changed in the config file by adding<br />
<strong>load_thumbnail_viewer</strong>
&lt;viewer&gt;<strong>.</strong></p>
<dl>
<dt><strong>-D</strong>, <strong>--external-menu</strong></dt>
<dd>
<p>Use an external menu instead of fzf. The default is <em>dmenu</em>.
This can also be set in the config file with
<strong>interface="ext"</strong>.</p>
</dd>
<dt><strong>-i</strong>, <strong>--interface=interface</strong></dt>
<dd>
<p>Use a custom interface script, which would be in
$YTFZF_CUSTOM_INTERFACES_DIR. This can also be set in the config file by
adding <strong>load_interface</strong>
&lt;interface&gt;<strong>.</strong></p>
</dd>
<dt><strong>--sort</strong></dt>
<dd>
<p>Sorts videos (after scraping) by upload date. This can also be set in
the config file by adding <strong>is_sort</strong>.</p>
</dd>
<dt><strong>--sort-name=name</strong></dt>
<dd>
<p>Calls a function set in $YTFZF_CONFIG_FILE. Or sources a script in
$YTFZF_SORT_NAMES_DIR (if it exists). See SORT NAMES in ytfzf(5) for
more information.</p>
</dd>
<dt><strong>--fancy-subs</strong></dt>
<dd>
<p>Whether or not to have a separator between each subscription. When
this option is used it automatically disables --sort as it will mess up
this option.<br />
This can also be set in the config file with
<strong>fancy_subs</strong>.</p>
</dd>
<dt><strong>--disable-back</strong></dt>
<dd>
<p>Whether or not to disable the back button in submenus.<br />
This can also be set in the config file with
<strong>enable_back_button</strong>. <strong>--disable-actions</strong>
Whether or not to disable actions such as submenus and the back
button.<br />
This can also be set in the config file with
<strong>enable_actions</strong>.</p>
</dd>
<dt><strong>--disable-submenus</strong></dt>
<dd>
<p>Whether or not to disable submenus.<br />
Submenus are the menus that happen after a playlist or channel
(currently only supported by youtube/invidious) is selected<br />
This can also be set in the config file with
<strong>enable_submenus</strong>.</p>
</dd>
<dt><strong>--keep-vars</strong></dt>
<dd>
<p>Whether or not options passed into ytfzf also get passed into
submenus. This can also be set in the config file with
<strong>keep_vars</strong>.</p>
</dd>
<dt><strong>--submenu-opts=opts</strong></dt>
<dd>
<p>The opts to use in the submenu.<br />
This can also be set in the config file with
<strong>submenu_opts</strong>.</p>
</dd>
<dt><strong>--submenu-scraping-opts=opts</strong></dt>
<dd>
<p><strong>DEPRECATED (use --submenu-opts instead)</strong> Does the
same thing as --submenu-opts.<br />
This can also be set in the config file with
<strong>submenu_scraping_opts</strong>.</p>
</dd>
</dl>
</blockquote>
<p>Auto selecting</p>
<blockquote>
<dl>
<dt><strong>-a</strong>, <strong>--auto-select</strong></dt>
<dd>
<p>Auto-play the first result.</p>
</dd>
<dt><strong>-A</strong>, <strong>--select-all</strong></dt>
<dd>
<p>Select all results.</p>
</dd>
<dt><strong>-r</strong>, <strong>--random-select</strong></dt>
<dd>
<p>Auto-play a random result.</p>
</dd>
<dt><strong>-S</strong> <em>sed address</em><strong>,
</strong>--select=<em>sed address</em></dt>
<dd>
<p>Auto-play a specific video.</p>
</dd>
</dl>
<blockquote>
<p>Examples:</p>
<blockquote>
<dl>
<dt><em>2</em></dt>
<dd>
<p>Select the second video</p>
</dd>
<dt><em>$</em></dt>
<dd>
<p>Select the last video</p>
</dd>
<dt><em>/^h/</em></dt>
<dd>
<p>Select all videos starting with h</p>
</dd>
</dl>
</blockquote>
</blockquote>
<dl>
<dt><strong>-n</strong> <em>number</em><strong>,
</strong>--link-count=<em>number</em></dt>
<dd>
<p>The <em>number</em> of videos to select with <strong>-a</strong> or
<strong>-r</strong>.</p>
</dd>
</dl>
</blockquote>
<p>Scrapers</p>
<blockquote>
<dl>
<dt><strong>-c</strong><em> scrapers</em><strong>,
</strong><em>--scrape=scrapers</em></dt>
<dd>
<p>Set which scraper to use. Multiple scrapers can be separated by comma
(,). The currently supported builtin scrapers are:</p>
<dl>
<dt><em>youtube</em>|<em>Y</em></dt>
<dd>
<p>Scrapes invidious' api with a search query</p>
</dd>
<dt><em>youtube-channel</em></dt>
<dd>
<p>Scrapes a youtube channel with youtube</p>
</dd>
<dt><em>invidious-channel</em></dt>
<dd>
<p>Scrapes a youtube channel with $invidious_instance<br />
When this scrape is active the search query is the link to a
channel.</p>
</dd>
<dt><em>video-recommended</em>|<em>R</em></dt>
<dd>
<p>Scrapes recommended videos from an invidious video link</p>
</dd>
<dt><em>youtube-playlist</em>|<em>invidious-playlist</em></dt>
<dd>
<p>Scrapes a youtube playlist<br />
When this scrape is active the search query is the link to a
playlist.</p>
</dd>
<dt><em>youtube-trending</em>|<em>T</em></dt>
<dd>
<p>Scrapes invidious' api to get youtube trending.<br />
When this scrape is active the search query is the tab of trending to
scrape.</p>
</dd>
<dt><em>M</em>|<em>multi</em></dt>
<dd>
<p>Uses ytfzf recursively to scrape multiple things with multiple
different options<br />
See <em>ytfzf -c M :help</em> for more info<br />
Tabs:</p>
<dl>
<dt><em>gaming</em></dt>
<dd>

</dd>
<dt><em>music</em></dt>
<dd>

</dd>
<dt><em>movies</em></dt>
<dd>

</dd>
</dl>
</dd>
<dt><em>youtube-subscriptions</em>|<em>S</em>|<em>SI</em></dt>
<dd>
<p><em>SI</em> Scrapes invidious for channels instead of youtube.
Scraping youtube may result in rate limiting.</p>
</dd>
<dt><em>scrape-list</em>|<em>SL</em></dt>
<dd>
<p>uses your $YTFZF_SCRAPELIST_FILE as scrape and search input. See
"scrape lists" ytfzf(5) for more information.</p>
</dd>
<dt><em>peertube</em>|<em>P</em></dt>
<dd>

</dd>
<dt><em>odysee</em>|<em>lbry</em>|<em>O</em></dt>
<dd>

</dd>
<dt><em>history</em>|<em>H</em></dt>
<dd>
<p>(Only if $enable_hist is enabled)</p>
</dd>
<dt><em>url</em>|<em>U</em></dt>
<dd>
<p>Opens the url in the video player and exits</p>
</dd>
<dt><em>u</em></dt>
<dd>
<p>Treats the url as an item, and will open fzf, or the external
menu.</p>
</dd>
<dt><em>comments</em></dt>
<dd>
<p>Scrapes the comments of a video link from youtube</p>
</dd>
</dl>
</dd>
<dt><strong>-H</strong>, <strong>--history</strong></dt>
<dd>
<p>Alias for -c H.<br />
Scrapes history file.</p>
</dd>
<dt><strong>--scrape+=scrapers</strong></dt>
<dd>
<p>Same as -c, but keeps the default scrape as well.</p>
</dd>
<dt><strong>--scraper-=scrapers</strong></dt>
<dd>
<p>Removes scraper from list of scrapers to use</p>
</dd>
<dt><strong>--multi-search</strong></dt>
<dd>
<p>Whether or not to use multi search.<br />
To use multi search, separate each search with a comma, this works well
when using multiple scrapers.<br />
This can also be set in the config file with
<strong>multi_search</strong>.</p>
</dd>
<dt><strong>--force-youtube</strong></dt>
<dd>
<p>When using the <em>youtube</em> scraper, convert the invidious links
to youtube links before playing/downloading.</p>
</dd>
</dl>
</blockquote>
<p>Scraper Options</p>
<blockquote>
<p>Currently, --video-duration, --type, --thumbnail-quality, and
--features only applies to the scrape: youtube/Y</p>
<dl>
<dt><strong>--pages=amount</strong></dt>
<dd>
<p>Amount of pages to scrape on youtube/invidious, and the comments
scraper. This can also be set in the config file with
<strong>pages_to_scrape</strong>.</p>
</dd>
<dt><strong>--pages-start=page</strong></dt>
<dd>
<p>The page to start on. This can also be set in the config file with
<strong>pages_start</strong>.</p>
</dd>
<dt><strong>--max-threads=amount</strong></dt>
<dd>
<p>Amount of threads that can be used to scrape youtube search,
playlists, and channels. (this does not apply to the subscription
scraper).<br />
This can also be set in the config file with
<strong>max_thread_count</strong>.</p>
</dd>
<dt><strong>--single-threaded</strong></dt>
<dd>
<p>Set the max_thread_count to 1, this has the same effect as making
everything single threaded. (this does not apply to the subscription
scraper).<br />
This can also bet set in the config file with
<strong>max_thread_count=1</strong>.</p>
</dd>
<dt><strong>--odysee-video-count=amount</strong></dt>
<dd>
<p>Amount of videos to scrape on odysee. This can also be set in the
config file with <strong>odysee_video_search_count</strong>.</p>
</dd>
<dt><strong>--nsfw</strong></dt>
<dd>
<p>Whether or not to search for nsfw videos.<br />
Only works with odysee/O This can also be set in the config file with
<strong>nsfw</strong>.</p>
</dd>
<dt><strong>--sort-by=sort</strong></dt>
<dd>
<p>Works with youtube/Y and odysee/O.<br />
To use a different sort for each scrape, use comma (,) to separate the
sorts.<br />
As apposed to --sort, this happens during the search, not after. Results
should sort by:</p>
<dl>
<dt><em>relevance</em></dt>
<dd>

</dd>
<dt><em>rating</em> (youtube only)</dt>
<dd>

</dd>
<dt><em>upload_date</em></dt>
<dd>

</dd>
<dt><em>oldest_first</em> (odysee only)</dt>
<dd>

</dd>
<dt><em>view_count</em> (youtube only)</dt>
<dd>

</dd>
</dl>
</dd>
<dt><strong>--upload-date=time-frame</strong></dt>
<dd>
<p>Works with youtube/Y and odysee/O<br />
To use a different sort for each scrape, use comma (,) to separate the
dates.<br />
Search for videos within the last:</p>
<dl>
<dt><em>hour</em></dt>
<dd>

</dd>
<dt><em>today</em></dt>
<dd>

</dd>
<dt><em>week</em></dt>
<dd>

</dd>
<dt><em>month</em></dt>
<dd>

</dd>
<dt><em>year</em></dt>
<dd>

</dd>
</dl>
</dd>
<dt><strong>--video-duration=duration</strong></dt>
<dd>
<p>Whether or not to search for long or short videos. Possible
options:</p>
<dl>
<dt><em>short</em></dt>
<dd>

</dd>
<dt><em>long</em></dt>
<dd>

</dd>
</dl>
</dd>
<dt><strong>--type=type</strong></dt>
<dd>
<p>The type of results to get.</p>
<dl>
<dt><em>video</em></dt>
<dd>

</dd>
<dt><em>playlist</em></dt>
<dd>

</dd>
<dt><em>channel</em></dt>
<dd>

</dd>
<dt><em>all</em></dt>
<dd>

</dd>
</dl>
</dd>
<dt><strong>--thumbnail-quality=</strong><em>quality</em></dt>
<dd>
<p>Select the quality of the thumbnails. Available options:</p>
<dl>
<dt><em>maxres</em></dt>
<dd>

</dd>
<dt><em>maxresdefault</em></dt>
<dd>

</dd>
<dt><em>sddefault</em></dt>
<dd>

</dd>
<dt><em>high</em> (default)</dt>
<dd>

</dd>
<dt><em>medium</em></dt>
<dd>

</dd>
<dt><em>default</em></dt>
<dd>

</dd>
<dt><em>start</em></dt>
<dd>
<p>The first frame of the video (low quality)</p>
</dd>
<dt><em>middle</em></dt>
<dd>
<p>The middle frame of the video (low quality)</p>
</dd>
<dt><em>end</em></dt>
<dd>
<p>The end frame of the video (low quality)</p>
</dd>
</dl>
</dd>
<dt><strong>--features=features</strong></dt>
<dd>
<p>The features to have on a video (comma separated).</p>
<dl>
<dt><em>hd</em></dt>
<dd>

</dd>
<dt><em>subtitles</em></dt>
<dd>

</dd>
<dt><em>creative_commons</em></dt>
<dd>

</dd>
<dt><em>3d</em></dt>
<dd>

</dd>
<dt><em>live</em></dt>
<dd>

</dd>
<dt><em>4k</em></dt>
<dd>

</dd>
<dt><em>360</em></dt>
<dd>

</dd>
<dt><em>location</em></dt>
<dd>

</dd>
<dt><em>hdr</em></dt>
<dd>

</dd>
</dl>
</dd>
<dt><strong>--region</strong></dt>
<dd>
<p>The region (country code) to search.<br />
Supported by the scrapes youtube/Y and youtube-trending/T</p>
</dd>
</dl>
</blockquote>
<p>Miscellaneous</p>
<blockquote>
<dl>
<dt><strong>--ii=instance</strong><em>,</em><strong>--invidious-instance=instance</strong></dt>
<dd>
<p>Use a different invidious instance.</p>
</dd>
<dt><strong>--rii</strong><em>,</em><strong>--refresh-inv-instance</strong></dt>
<dd>
<p>If this flag is provided, refresh instance cache with healthy
instances using Invidious API</p>
</dd>
<dt><strong>--available-inv-instances</strong></dt>
<dd>
<p>Prints the invidious instances that may be used and exits.</p>
</dd>
<dt><strong>--channel-link=link</strong></dt>
<dd>
<p>Converts channel links from 'https://youtube.com/c/name' to
'https://youtube.com/channel/id'</p>
</dd>
<dt><strong>-q</strong></dt>
<dd>
<p>Use search history instead of a search. This can also be set in the
config file with <strong>search_source=hist</strong>.</p>
</dd>
<dt><strong>--search-source</strong></dt>
<dd>
<p>The source to use for the search query. Valid values include:</p>
<dl>
<dt>args</dt>
<dd>
<p>Use commandline arguments as the search (default)</p>
</dd>
<dt>prompt</dt>
<dd>
<p>Ask for a search via a prompt</p>
</dd>
<dt>hist</dt>
<dd>
<p>Use search history.</p>
</dd>
<dt>next</dt>
<dd>
<p>Used internally to use the next search in the list when
<strong>multi_search</strong> is enabled.</p>
</dd>
<dt>fn-args</dt>
<dd>
<p>Used internally to use the function arguments passed to the function
as the source.</p>
</dd>
<dt>&lt;custom&gt;</dt>
<dd>
<p>A custom search source may be used if a function called
get_search_from_&lt;source&gt; exists. The function must set the _search
variable to a search.</p>
</dd>
</dl>
</dd>
<dt><strong>-x</strong>,
<strong>--history-clear=&lt;search|watch&gt;</strong></dt>
<dd>
<p>Clear search and watch history (if -x or --history-clear is
used)<br />
To specify either search or watch history use
--history-clear=&lt;search|watch&gt;</p>
</dd>
<dt><strong>--keep-cache</strong></dt>
<dd>
<p>Whether or not to keep cache after <em>ytfzf</em> exists. This can
also be set in the config file with <strong>keep_cache</strong>.</p>
</dd>
<dt><strong>--ytdl-opts=</strong><em>option</em></dt>
<dd>
<p>Pass command-line options to youtube-dl when downloading.</p>
</dd>
</dl>
<pre><code>example: --ytdl-opts=&quot;</code></pre>
<dl>
<dt><strong>--ytdl-path=</strong><em>path</em></dt>
<dd>
<p>Specify the path to youtube-dl or a fork of youtube-dl for
downloading.<br />
This can also be set in the config file with
<strong>ytdl_path</strong>.</p>
</dd>
<dt><strong>-e</strong><em>, </em><strong>--ext=extension</strong></dt>
<dd>
<p>Load an extension.<br />
You may also add <em>load_extension extension</em> to your config
file.</p>
</dd>
<dt><strong>--list-addons</strong></dt>
<dd>
<p>Lists all addons and exits.</p>
</dd>
<dt><strong>--thumbnail-log</strong></dt>
<dd>
<p>Sets the file to log thumbnail debug info to. This can also be set in
the config file with <strong>thumbnail_debug_log</strong>.</p>
</dd>
</dl>
</blockquote>
<h1>CONFIGURATION</h1>
<p>The default behaviour of <strong>ytfzf</strong> can be changed by
modifying the config file. See <strong>ytfzf</strong>(5) for more
information.</p>
<h1>ADDONS</h1>
<p>There are a few types of addons,<br />
<strong>interfaces (-i, --interface)</strong><br />
<strong>scrapers (-c, --scrape)</strong><br />
<strong>sort-names (--sort-name)</strong><br />
<strong>thumbnail-viewers (-T, --thumb-viewer)</strong><br />
<strong>url-handlers (-u, --url_handler)</strong><br />
<strong>extensions (-e, --ext)</strong></p>
<p>To install an addon, place the addon in
<em>$YTFZF_SYSTEM_ADDON_DIR/&lt;addon-type&gt;/addon-name</em></p>
<p>To use an addon, use one of the options listed above, or add<br />
<strong>load_interface &lt;interface&gt;</strong><br />
<strong>scrape=&lt;scraper&gt;</strong><br />
<strong>load_sort_name &lt;sort-name&gt;</strong><br />
<strong>load_thumbnail_viewer &lt;viewer&gt;</strong><br />
<strong>load_url_handler &lt;url-handler&gt;</strong><br />
<strong>load_extension &lt;ext&gt;</strong><br />
In your configuration file</p>
<h1>EXIT CODES</h1>
<dl>
<dt><strong>0</strong></dt>
<dd>
<p>Success</p>
</dd>
<dt><strong>1</strong></dt>
<dd>
<p>General error</p>
</dd>
<dt><strong>2</strong></dt>
<dd>
<p>Invalid --option, option value, or configuration error.</p>
</dd>
<dt><strong>3</strong></dt>
<dd>
<p>Missing dependency</p>
</dd>
<dt><strong>5</strong></dt>
<dd>
<p>Empty search</p>
</dd>
</dl>
<h1>ENVIRONMENT</h1>
<dl>
<dt><strong>$YTFZF_CONFIG_DIR</strong></dt>
<dd>
<p>The directory to store config files. The default is
<em>$XDG_CONFIG_HOME/ytfzf (or ~/.config/ytfzf)</em></p>
</dd>
<dt><strong>$YTFZF_CONFIG_FILE</strong></dt>
<dd>
<p>The configuration file to use. The default is
<em>$YTFZF_CONFIG_DIR/conf.sh</em></p>
</dd>
<dt><strong>$YTFZF_SUBSCRIPTIONS_FILE</strong></dt>
<dd>
<p>The subscriptions file to use. The default is
<em>$YTFZF_CONFIG_DIR/subscriptions</em></p>
</dd>
<dt><strong>$YTFZF_SCRAPELIST_FILE</strong></dt>
<dd>
<p>The scrapelist file to use. The default is
<em>$YTFZF_CONFIG_DIR/scrapelist</em></p>
</dd>
<dt><strong>$YTFZF_THUMBNAIL_VIEWERS_DIR</strong></dt>
<dd>
<p>The directory to keep additional thumbnail viewers. The default is
<em>$YTFZF_CONFIG_DIR/thumbnail-viewers</em></p>
</dd>
<dt><strong>$YTFZF_CUSTOM_SCRAPERS_DIR</strong></dt>
<dd>
<p>The directory to store custom scraper scripts in The default is
<em>$YTFZF_CONFIG_DIR/scrapers</em></p>
</dd>
<dt><strong>$YTFZF_CUSTOM_INTERFACES_DIR</strong></dt>
<dd>
<p>The directory to store custom interface scripts in the default is
<em>$YTFZF_CONFIG_DIR/interfaces</em></p>
</dd>
<dt><strong>$YTFZF_SORT_NAMES_DIR</strong></dt>
<dd>
<p>The directory to store custom sort-name scripts in the default is
<em>$YTFZF_CONFIG_DIR/sort-names</em></p>
</dd>
<dt><strong>$YTFZF_URL_HANDLERS_DIR</strong></dt>
<dd>
<p>The directory to store custom url handlers in the default is
<em>$YTFZF_CONFIG_DIR/url-handlers</em></p>
</dd>
<dt><strong>$YTFZF_CUSTOM_THUMBNAILS_DIR</strong></dt>
<dd>
<p>The directory to store custom thumbnails the default is
<em>$YTFZF_CONFIG_DIR/thumbnails</em></p>
</dd>
<dt><strong>$YTFZF_EXTENSIONS_DIR</strong></dt>
<dd>
<p>The directory to store extensions the default is
<em>$YTFZF_CONFIG_DIR/extensions</em></p>
</dd>
<dt><strong>$YTFZF_SYSTEM_ADDON_DIR</strong></dt>
<dd>
<p>The directory to store system installed addons. The default may vary
depending on how you installed ytfzf.</p>
</dd>
<dt><strong>$YTFZF_CHECK_VARS_EXISTS</strong></dt>
<dd>
<p>Whether or not to check if variables are set in the environment
before setting default values. The default is <em>1</em></p>
</dd>
<dt><strong>$YTFZF_TEMP_DIR</strong></dt>
<dd>
<p>The temporary directory The default is is
<em>$TMPDIR/ytfzf-$user-id.</em><br />
If $TMPDIR is not defined it will use /tmp</p>
</dd>
</dl>
<h1>FILES</h1>
<dl>
<dt><em>~/.config/ytfzf/conf.sh</em></dt>
<dd>
<p>The configuration file. If submenu-conf.sh does not exist, this will
also be used as the config in submenus</p>
</dd>
<dt><em>~/.config/ytfzf/submenu-conf.sh</em></dt>
<dd>
<p>The submenu configuration file</p>
</dd>
<dt><em>~/.config/ytfzf/subscriptions</em></dt>
<dd>
<p>The subscriptions file.</p>
</dd>
</dl>
<h1>CACHE</h1>
<p>Each instance of ytfzf has its own directory in $YTFZF_TEMP_DIR, if
$keep_cache is enabled, it uses $cache_dir instead.<br />
The structure of each instance folder looks like this: (&lt;&gt;
represents a placeholder, ? means optional)<br />
If an addon scraper is used, it may use undocumented files.</p>
<blockquote>
<pre><code>$cache_dir
| -- watch_hist
| -- &lt;search&gt;-&lt;pid&gt;
|  | -- searches.list
|  | -- post-scrape
|  | -- &lt;submenu-search&gt;-&lt;submenu-pid&gt;?
|  | -- thumbnails?
|  | -- environment
|  | -- tmp
|  |  | -- curl_config
|  |  | -- &lt;scrape&gt;.html
|  |  | -- &lt;scrape&gt;.json
|  |  | -- &lt;scrape&gt;.json.final?
|  |  | -- menu_keypress
|  |  | -- all-ids.list
|  |  | -- downloaded-ids.list
|  | -- ids
|  | -- videos_json</code></pre>
</blockquote>
<p>An explanation of each directory/file:</p>
<blockquote>
<dl>
<dt><em>searches.list</em></dt>
<dd>
<p>A list of all searches<br />
If --multi-search is enabled, each search is separated by a new line</p>
</dd>
<dt><em>watch_hist</em></dt>
<dd>
<p>The watch history file.</p>
</dd>
<dt><em>&lt;search&gt;-&lt;pid&gt;</em></dt>
<dd>
<p>An instance's parent folder.<br />
If no search was given it uses the name
"SCRAPE-&lt;scrape&gt;-&lt;pid&gt;" instead.</p>
</dd>
<dt><em>post-scrape</em></dt>
<dd>
<p>A folder that contains files relating to the scraping of a selected
result.</p>
</dd>
<dt><em>&lt;submenu-search&gt;-&lt;submenu-pid&gt;</em></dt>
<dd>
<p>Created when a submenu is opened (eg: when a channel/playlist is
selected).</p>
</dd>
<dt><em>thumbnails</em></dt>
<dd>
<p>Stores the thumbnails for the instance (only with -t).</p>
</dd>
<dt><em>environment</em></dt>
<dd>
<p>Every variable that is set and it's value, in that instance of
ytfzf</p>
</dd>
<dt><em>tmp</em></dt>
<dd>
<p>Stores less important temporarily used files.</p>
</dd>
<dt><em>curl_config</em></dt>
<dd>
<p>The configuration file for curl for downloading thumbnails (only with
-t).</p>
</dd>
<dt><em>&lt;scrape&gt;.html</em></dt>
<dd>
<p>For scrapers that need to scrape websites, this is the output of
curl.</p>
</dd>
<dt><em>&lt;scrape&gt;.json</em></dt>
<dd>
<p>The json scraped from a website.</p>
</dd>
<dt><em>&lt;scrape&gt;.json.final</em></dt>
<dd>
<p>The final json scraped from a website. (Is used when multiple threads
are used for scraping)</p>
</dd>
<dt><em>menu_keypress</em></dt>
<dd>
<p>The key pressed in fzf.</p>
</dd>
<dt><em>all-ids.json</em></dt>
<dd>
<p>File that contains all scraped ids. Mainly to compare against
downloaded-ids.json</p>
</dd>
<dt><em>downloaded-ids.json</em></dt>
<dd>
<p>File that contains which thumbnails have been downloaded</p>
</dd>
<dt><em>ids</em></dt>
<dd>
<p>The file that stores the id of each selected video.</p>
</dd>
<dt><em>videos_json</em></dt>
<dd>
<p>The file that stores a json of all videos displayed in fzf.<br />
This file is very helpful for making playlists as it is in the same
format.</p>
</dd>
</dl>
</blockquote>
<h1>AUTHOR</h1>
<p>Originally written by pystardust.
<em>&lt;</em>https://github.com/pystardust<em>&gt;</em></p>
<h1>BUGS</h1>
<p>Report bugs on github
<em>&lt;</em>https://github.com/pystardust/ytfzf/issues<em>&gt;</em></p>
<h1>SEE ALSO</h1>
<p><strong>ytfzf</strong>(5) <strong>youtube-dl</strong>(1),
<strong>mpv</strong>(1) <strong>fzf</strong>(1)
<strong>dmenu</strong>(1)</p>
<h1>COPYRIGHT</h1>
<p><strong>ytfzf</strong> is free software: you can redistribute it
and/or modify it under the terms of the <em>GNU General Public License
version 3</em> as published by the Free Software Foundation.</p>
<p><strong>ytfzf</strong> is distributed in the hope that it will be
useful but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General
Public License for more details.</p>
<p>You should have received a copy of the GNU General Public License
along with <strong>ytfzf</strong>. If not, see
<em>&lt;</em>https://www.gnu.org/licenses/<em>&gt;.</em></p>
