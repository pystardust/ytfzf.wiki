<h1>NAME</h1>
<p>ytfzf - the configuration file for <strong>ytfzf</strong>.</p>
<h1>SYNOPSIS</h1>
<p><em>~/.config/ytfzf/conf.sh</em></p>
<h1>DESCRIPTION</h1>
<p>The configuration file is a <em>.sh</em> file and can be used as
such. The file can be completely empty and <strong>ytfzf</strong> will
still work with the default settings. The options should be set as
environment variables and functions.</p>
<h1>CONFIGURATION FILES</h1>
<p>Configuration files are stored in <em>$XDG_CONFIG_HOME/ytfzf (or
$HOME/.config/ytfzf)</em>.</p>
<h2>conf.sh</h2>
<p>A shell script that gets sourced into ytfzf when ytfzf is run.</p>
<h2>subscriptions</h2>
<p>A file that is a list of links to youtube channel's video page, such
as:</p>
<blockquote>
<pre><code>https://www.youtube.com/channel/UCtMVHI3AJD4Qk4hcbZnI9ZQ</code></pre>
</blockquote>
<p>If a channel appears similar to
"https://www.youtube.com/c/SomeOrdinaryGamers", run<br />
ytfzf
--channel-link="https://www.youtube.com/c/SomeOrdinaryGamers"<br />
Before adding it to your subscriptions file</p>
<p>A comment can be created by having '#comment' on its own line or
after a link. For example:</p>
<blockquote>
<pre><code>link-to-channel
#comment
link-to-channel #best channel</code></pre>
</blockquote>
<h2>scrapers</h2>
<p>A folder that contains executable files that scrape websites See
CUSTOM SCRAPERS for more information</p>
<h1>CONFIGURATION OPTIONS</h1>
<h2>VARIABLES</h2>
<p>conf.sh is used mainly for setting variables for
<strong>ytfzf</strong>. If a variable has no default, that means it is
set to an empty string.<br />
To set a variable in conf.sh be sure to use<br />
variable_name="value"<br />
leave out the $ at the start of the variable name.</p>
<p>Files and directories</p>
<blockquote>
<dl>
<dt>$<strong>cache_dir</strong></dt>
<dd>
<p>The directory to store cache files in.<br />
It is highly recommended to only change this if $__is_submenu is 0, or
funky things could happen<br />
<em>default:</em> $XDG_CACHE_HOME/ytfzf (or $HOME/.cache/ytfzf)</p>
</dd>
<dt>$<strong>hist_file</strong></dt>
<dd>
<p>The file to write watch history to if $enable_hist is 1<br />
It is highly recommended to only change this if $__is_submenu is 0, or
funky things could happen<br />
<em>default:</em> $cache_dir/watch_hist</p>
</dd>
<dt>$<strong>search_hist_file</strong></dt>
<dd>
<p>The file to write search history to if $enable_search_hist is 1<br />
<em>default:</em> $cache_dir/search_hist</p>
</dd>
<dt>$<strong>ytfzf_selected_urls</strong></dt>
<dd>
<p>The file to store the ids of selected video(s) in.<br />
<em>default:</em> $cache_dir/urls</p>
</dd>
<dt>$<strong>ytfzf_video_json_file</strong></dt>
<dd>
<p>The file to store the json data of scraped videos.<br />
<em>default:</em> $cache_dir/videos_json</p>
</dd>
</dl>
</blockquote>
<p>How to play the selected videos.</p>
<blockquote>
<dl>
<dt>$<strong>is_detach</strong></dt>
<dd>
<p>Whether or not to detach the video player from the terminal.<br />
<em>default:</em> 0</p>
</dd>
<dt>$<strong>is_audio_only</strong></dt>
<dd>
<p>Whether or not to only play audio.<br />
<em>default:</em> 0</p>
</dd>
<dt>$<strong>is_fullscreen</strong></dt>
<dd>
<p>Whether or not to play in fullscreen mode.<br />
<em>default:</em> 0</p>
</dd>
<dt>$<strong>url_handler</strong></dt>
<dd>
<p>The function/programs to handle the selected videos<br />
See URL handlers for a list of built-in url handlers <em>default:</em>
multimedia_player</p>
</dd>
<dt>$<strong>yt_video_link_domain</strong></dt>
<dd>
<p>The domain to play youtube videos from (does not apply to odysee and
peertube or youtube playlists)<br />
<em>default:</em> https://www.youtube.com</p>
</dd>
<dt>$<strong>info_to_print</strong></dt>
<dd>
<p>The information to print instead of playing a video. The available
options for this variable are:</p>
<dl>
<dt><em>L</em> | <em>l</em> | <em>link</em></dt>
<dd>
<p>Print the URL of the selected videos.</p>
</dd>
<dt><em>VJ</em> | <em>vj</em> | <em>video-json</em></dt>
<dd>
<p>Prints the json of the selected videos.</p>
</dd>
<dt><em>J</em> | <em>j</em> | <em>json</em></dt>
<dd>
<p>Prints the json of all the videos in the search results.</p>
</dd>
<dt><em>F</em> | <em>f</em> | <em>format</em></dt>
<dd>
<p>Prints the video format being used.</p>
</dd>
<dt><em>R</em> | <em>r</em> | <em>raw</em></dt>
<dd>
<p>Prints the data of the selected videos, as appears in the menu.</p>
</dd>
</dl>
</dd>
</dl>
<dl>
<dt>$<strong>info_wait_action</strong></dt>
<dd>
<p>The action to do when $info_wait is 1.<br />
Valid actions:</p>
<dl>
<dt><em>q</em></dt>
<dd>
<p>quit (will go back to menu, if $is_loop is 1).</p>
</dd>
<dt><em>Q</em></dt>
<dd>
<p>quit regardless if loop is enabled or not.</p>
</dd>
<dt><em>m</em></dt>
<dd>
<p>return to menu.<br />
<em>default:</em> q</p>
</dd>
</dl>
</dd>
</dl>
<dl>
<dt><strong>$</strong>info_wait</dt>
<dd>
<p>Whether or not to wait for input after printing info.<br />
<em>default:</em> 0</p>
</dd>
<dt>$<strong>video_pref</strong></dt>
<dd>
<p>The video preference to use for youtube-dl in mpv.<br />
<em>default:</em> bestvideo</p>
</dd>
<dt>$<strong>audio_pref</strong></dt>
<dd>
<p>The audio preference to use for youtube-dl in mpv.<br />
<em>default:</em> bestaudio</p>
</dd>
<dt>$<strong>ytdl_pref</strong></dt>
<dd>
<p>The preference to use for youtube-dl in mpv.<br />
<em>default:</em>
$video_pref+$audio_pref/best/$video_pref/$audio_pref</p>
</dd>
<dt>$<strong>url_handler_opts</strong></dt>
<dd>
<p>Opts to pass to the url handler, by default this will pass extra opts
to mpv. This can also be set in the config file with
<strong>url_handler_opts</strong></p>
</dd>
</dl>
</blockquote>
<p>Menu options</p>
<blockquote>
<dl>
<dt>$<strong>interface</strong></dt>
<dd>
<p>The interface/menu to use.<br />
Valid options.</p>
<dl>
<dt><em>ext</em></dt>
<dd>
<p>same as -D</p>
</dd>
<dt><em>scripting</em></dt>
<dd>
<p>is applied when -a, -r, or -A is used</p>
</dd>
<dt><em>''</em></dt>
<dd>
<p>default</p>
</dd>
</dl>
</dd>
</dl>
<dl>
<dt>$<strong>external_menu_len</strong></dt>
<dd>
<p>The amount of cols in interface_ext, (-D)<br />
<em>default:</em> 210</p>
</dd>
<dt>$<strong>fzf_preview_side</strong></dt>
<dd>
<p>The side to show the preview in fzf.<br />
Valid options:</p>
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
<dt><em>default:</em> left</dt>
<dd>

</dd>
</dl>
</dd>
</dl>
<dl>
<dt>$<strong>thumbnail_viewer</strong></dt>
<dd>
<p>The program to display images for thumbnail previews<br />
Valid options:</p>
<dl>
<dt><em>chafa</em></dt>
<dd>

</dd>
<dt><em>chafa-16</em></dt>
<dd>
<p>Uses chafa with 16 colors</p>
</dd>
<dt><em>chafa-tty</em></dt>
<dd>
<p>Uses chafa with 4 colors</p>
</dd>
<dt><em>catimg</em></dt>
<dd>

</dd>
<dt><em>catimg-256</em></dt>
<dd>
<p>Uses catimg with 256 colors</p>
</dd>
<dt><em>mpv</em></dt>
<dd>
<p>Uses the mpv player to display the images<br />
Works well with tiling window managers.</p>
</dd>
<dt><em>imv</em></dt>
<dd>
<p>Similar to mpv, but is a dedicated image viewer</p>
</dd>
<dt><em>kitty</em></dt>
<dd>
<p>For the kitty terminal.</p>
</dd>
<dt><em>swayimg</em></dt>
<dd>
<p>Only works on the sway wayland compositor</p>
</dd>
<dt><em>default:</em> ueberzug</dt>
<dd>

</dd>
</dl>
</dd>
</dl>
<dl>
<dt>$<strong>show_formats</strong></dt>
<dd>
<p>Whether or not to bring up the format selection menu.<br />
<em>default:</em> 0</p>
</dd>
<dt>$<strong>format_selection_screen</strong></dt>
<dd>
<p>The format that selection screen will use. Types:</p>
<p><em>simple</em> <em>normal</em><br />
<em>default:</em> simple</p>
</dd>
</dl>
<dl>
<dt>$<strong>format_selection_sort</strong></dt>
<dd>
<p>The --format-sort to use in ytdl.<br />
<em>default:</em> height</p>
</dd>
<dt>$<strong>enable_submenus</strong></dt>
<dd>
<p>Whether or not to enable submenus,<br />
A submenu is a menu that appears after a playlist or channel is
selected. (Currently only supported with youtube/invidious scraper)
<em>default:</em> 1</p>
</dd>
<dt><strong>$</strong>keep_vars</dt>
<dd>
<p>Whether or not options passed into ytfzf also get passed into
submenus</p>
</dd>
<dt>$<strong>enable_back_button</strong></dt>
<dd>
<p>Whether or not to enable back button in submenus. <em>default:</em>
1</p>
</dd>
<dt>$<strong>submenu_opts</strong></dt>
<dd>
<p>Options to use in submenus. <em>default:</em></p>
</dd>
<dt>$<strong>submenu_scraping_opts</strong></dt>
<dd>
<p><strong>DEPRECATED (use submenu_opts instead)</strong> Does the same
thing as $submenu_opts <em>default:</em></p>
</dd>
<dt>$<strong>is_sort</strong></dt>
<dd>
<p>Whether or not to sort scraped videos by date in the menu
<em>default:</em> 0</p>
</dd>
<dt>$<strong>fancy_subs</strong></dt>
<dd>
<p>Whether or not to have a separator between each subscription
<em>default:</em> 0</p>
</dd>
<dt>$<strong>fancy_subs_left</strong></dt>
<dd>
<p>The text to display on the left of the channel name when fancy_subs
is 1. <em>default:</em> -------------</p>
</dd>
<dt>$<strong>fancy_subs_right</strong></dt>
<dd>
<p>The text to display on the right of the channel name when fancy_subs
is 1. <em>default:</em> $fancy_subs_left</p>
</dd>
<dt>$<strong>show_thumbnails</strong></dt>
<dd>
<p>Whether or not to show thumbnails in fzf.<br />
<em>default:</em> 0</p>
</dd>
</dl>
<p><strong>$</strong>async_thumbnails Whether or not to download
thumbnails asynchronously.<br />
Downloading asynchronously will open the menu before all thumbnails are
downloaded. <em>default:</em> 0</p>
<dl>
<dt>$<strong>skip_thumb_download</strong></dt>
<dd>
<p>Whether or not to skip thumbnail download.<br />
<em>default:</em> 0</p>
</dd>
<dt>$<strong>thumbnail_quality</strong></dt>
<dd>
<p>Select the quality of the thumbnails. Currently only supports youtube
(uses invidious api).<br />
This does not work for the '<strong>-cS</strong>' scraper as it scrapes
youtube not invidious (use '<strong>SI</strong>' instead).<br />
For lower internet speeds it is recommended to use default.<br />
Available options:</p>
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
</dl>
<p><br />
</p>
<dl>
<dt>$notify_playing</dt>
<dd>
<p>Whether or not to send a notification when a video is about to be
played.<br />
<em>default:</em> 0</p>
</dd>
<dt>$<strong>is_loop</strong></dt>
<dd>
<p>Whether or not to show the menu after the selected videos have
stopped playing.<br />
<em>default:</em> 0</p>
</dd>
<dt>$<strong>search_again</strong></dt>
<dd>
<p>Whether or not to make another search after fzf is closed.<br />
<em>default:</em> 0</p>
</dd>
<dt>$<strong>download_shortcut</strong></dt>
<dd>
<p>The shortcut to download the selected videos.<br />
<em>default:</em> alt-d</p>
</dd>
<dt>$<strong>video_shortcut</strong></dt>
<dd>
<p>The shortcut to watch the selected videos.<br />
<em>default:</em> alt-v</p>
</dd>
<dt>$<strong>audio_shortcut</strong></dt>
<dd>
<p>The shortcut to listen to the selected videos.<br />
<em>default:</em> alt-m</p>
</dd>
<dt>$<strong>detach_shortcut</strong></dt>
<dd>
<p>The shortcut to use the detach player.<br />
<em>default:</em> alt-e</p>
</dd>
<dt>$<strong>print_link_shortcut</strong></dt>
<dd>
<p>The shortcut to use to print the link.<br />
<em>default:</em> alt-l</p>
</dd>
<dt>$<strong>show_formats_shortcut</strong></dt>
<dd>
<p>The shortcut to show formats before playing the video.<br />
<em>default:</em> alt-f</p>
</dd>
<dt>$<strong>info_shortcut</strong></dt>
<dd>
<p>The shortcut to get all info about the selected video.<br />
<em>default:</em> alt-i</p>
</dd>
<dt>$<strong>search_again_shortcut</strong></dt>
<dd>
<p>The shortcut to make another search.<br />
<em>default:</em> alt-s</p>
</dd>
<dt>$<strong>next_page_shortcut</strong></dt>
<dd>
<p>The shortcut to scrape the next page.<br />
Currently only applies to the comments scrape. <em>default:</em>
alt-p</p>
</dd>
<dt>$<strong>shortcut_binds</strong></dt>
<dd>
<p>The keys to listen for in fzf.<br />
<em>default:</em>
Enter,double-click,$next_page_shortcut,$download_shortcut,$video_shortcut,$detach_shortcut,$print_link_shortcut,$show_formats_shortcut,$info_shortcut,$search_again_shortcut,$custom_shortcut_binds</p>
</dd>
<dt>$<strong>custom_shortcut_binds</strong></dt>
<dd>
<p>The custom shortcut keys. Automatically appended to
$shortcut_binds<br />
If $shortcut_binds is set manually, this must also manually be
appended.</p>
</dd>
</dl>
</blockquote>
<p>Auto selecting</p>
<blockquote>
<dl>
<dt>$<strong>is_auto_select</strong></dt>
<dd>
<p>Whether or not to auto select the first -n videos. (only works if
$interface=scripting)<br />
<em>default:</em> 0</p>
</dd>
<dt>$<strong>is_random_select</strong></dt>
<dd>
<p>Whether or not to randomly select -n videos. (only works if
$interface=scripting)<br />
<em>default:</em> 0</p>
</dd>
<dt>$<strong>is_specific_select</strong></dt>
<dd>
<p>Whether or not to select a specific video (use $
scripting_video_count to specify which) (only works if
$interface=scripting)<br />
<em>default:</em> 0</p>
</dd>
<dt>$<strong>scripting_video_count</strong></dt>
<dd>
<p>The amount of videos to get with -a or -r.<br />
<em>default:</em> 1</p>
</dd>
</dl>
</blockquote>
<p>Scrapers</p>
<blockquote>
<dl>
<dt>$<strong>scrape</strong></dt>
<dd>
<p>The website to scrape by default. The currently supported options
are:</p>
<dl>
<dt><em>youtube</em>,</dt>
<dd>

</dd>
<dt><em>youtube-trending</em>,</dt>
<dd>

</dd>
<dt><em>youtube-subscriptions</em>,</dt>
<dd>

</dd>
<dt><em>peertube</em>,</dt>
<dd>

</dd>
<dt><em>odysee</em>/<em>lbry</em>.</dt>
<dd>

</dd>
<dt><em>youtube-playlist</em>,</dt>
<dd>

</dd>
<dt><em>youtube-channel</em>,</dt>
<dd>

</dd>
<dt><em>invidious-channel</em>,</dt>
<dd>

</dd>
<dt><em>video-recommended</em>,</dt>
<dd>

</dd>
<dt><em>playlist/json-file</em>,</dt>
<dd>

</dd>
</dl>
<p>The search will be a path to a json file layed out as described in
VIDEO JSON FORMAT</p>
<dl>
<dt><em>history</em>,</dt>
<dd>

</dd>
<dt><em>url/U</em>,</dt>
<dd>

</dd>
<dt><em>u</em>,</dt>
<dd>

</dd>
<dt><em>M</em>/<em>multi</em>,</dt>
<dd>

</dd>
<dt><em>comments</em></dt>
<dd>
<p><br />
<em>default:</em> youtube</p>
</dd>
</dl>
</dd>
</dl>
<dl>
<dt>$<strong>multi_search</strong></dt>
<dd>
<p>Whether or not to enable multi search. <em>default:</em> 0</p>
</dd>
<dt>$<strong>search_sort_by</strong></dt>
<dd>
<p>The attribute to sort by when searching.</p>
<dl>
<dt><em>relevance</em> (default)</dt>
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
<dt><em>view_count</em> (youtbe only)</dt>
<dd>

</dd>
</dl>
</dd>
</dl>
<dl>
<dt>$<strong>search_upload_date</strong></dt>
<dd>
<p>Search for videos within the last:</p>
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
</dl>
<dl>
<dt>$<strong>search_video_duration</strong></dt>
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
</dl>
<dl>
<dt>$<strong>search_result_type</strong></dt>
<dd>
<p>The type of results to get.</p>
<dl>
<dt><em>video</em> (default)</dt>
<dd>

</dd>
<dt><em>playlist</em></dt>
<dd>

</dd>
<dt><em>channel</em></dt>
<dd>

</dd>
<dt><em>all</em> (may not work on some instances)</dt>
<dd>

</dd>
</dl>
</dd>
</dl>
<dl>
<dt>$<strong>nsfw</strong></dt>
<dd>
<p>Whether or not to search for nsfw videos in odysee/O.<br />
<em>default:</em> false</p>
</dd>
<dt>$<strong>search_result_features</strong></dt>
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
</dl>
<dl>
<dt>$<strong>search_region</strong></dt>
<dd>
<p>The region (country code) to search. <em>default:</em> US</p>
</dd>
<dt>$<strong>invidious_instance</strong></dt>
<dd>
<p>The instance of invidious to use.<br />
<em>default:</em> https://vid.puffyan.us</p>
</dd>
<dt>$<strong>pages_to_scrape</strong></dt>
<dd>
<p>The amount of pages to scrape on youtube/invidious.<br />
<em>default:</em> 1</p>
</dd>
<dt>$<strong>pages_start</strong></dt>
<dd>
<p>The starting page to scrape.<br />
<em>default:</em> 1</p>
</dd>
<dt>$<strong>max_thread_count</strong></dt>
<dd>
<p>The amount of threads that can be used while scraping youtube search,
playlists, and channels. (this does not apply to the subscription
scraper)<br />
<em>default:</em> 20</p>
</dd>
<dt>$<strong>odysee_video_search_count</strong></dt>
<dd>
<p>The amount of videos to scrape on odysee.<br />
<em>default:</em> 30</p>
</dd>
<dt>$<strong>sub_link_count</strong></dt>
<dd>
<p>The amount of videos to scrape per channel when getting
subscriptions.<br />
<em>default:</em> 2</p>
</dd>
</dl>
</blockquote>
<p>Misc</p>
<blockquote>
<dl>
<dt>$<strong>scrape_search_exclude</strong></dt>
<dd>
<p>The scrapers to not ask for a search query.<br />
Be sure to have a space at the end and beginning of the string.<br />
<em>default:</em> youtube-subscriptions S SI T youtube-trending H
history </p>
</dd>
<dt>$<strong>custom_scrape_search_exclude</strong></dt>
<dd>
<p>Extra scrapers to not ask for a search query.<br />
This will automatically be appended to $ scrape_search_exclude.<br />
In addition, you do not need spaces at the start, and end, only between
scrapers. <em>default:</em></p>
</dd>
<dt>$<strong>gap_space</strong></dt>
<dd>
<p>A number of spaces equal to half the width of your terminal<br />
<em>default:</em> 115 spaces</p>
</dd>
<dt>$<strong>enable_hist</strong></dt>
<dd>
<p>Whether or not to keep track of history<br />
<em>default:</em> 1</p>
</dd>
<dt>$<strong>enable_search_hist</strong></dt>
<dd>
<p>Whether or not to keep track of search history<br />
<em>default:</em> 1</p>
</dd>
<dt>$<strong>search_source</strong></dt>
<dd>
<p>How to get the search query. The builtin values for this are:</p>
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
</dl>
</dd>
</dl>
<dl>
<dt>$<strong>log_level</strong></dt>
<dd>
<p>How much debug information to log.</p>
<dl>
<dt><em>2</em></dt>
<dd>
<p>Log everything</p>
</dd>
<dt><em>1</em></dt>
<dd>
<p>Log only warnings and errors</p>
</dd>
<dt><em>0</em></dt>
<dd>
<p>Log only errors</p>
</dd>
<dt><em>default:</em> 2</dt>
<dd>

</dd>
</dl>
</dd>
</dl>
<dl>
<dt>$<strong>useragent</strong></dt>
<dd>
<p>The useragent to use when scraping websites.<br />
<em>default:</em> "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36
(KHTML, like Gecko) Chrome/88.0.4324.152 Safari/537.36"</p>
</dd>
<dt>$<strong>ytdl_opts</strong></dt>
<dd>
<p>The command-line options to pass to youtube-dl when downloading.</p>
</dd>
<dt>$<strong>ytdl_path</strong></dt>
<dd>
<p>Path to youtube-dl or a fork of youtube-dl for downloading.<br />
If <em>yt-dlp</em> is installed that will be preferred over
<em>youtube-dl</em><br />
<em>default:</em> youtube-dl</p>
</dd>
</dl>
</blockquote>
<p>Option Parsing</p>
<blockquote>
<dl>
<dt>$<strong>long_opt_char</strong></dt>
<dd>
<p>The char to use for long opts.<br />
<em>default:</em> -</p>
</dd>
<dt>$<strong>YTFZF_CHECK_VARS_EXISTS</strong></dt>
<dd>
<p>Whether or not to check if variables in the environment already exist
when setting default options.<br />
This option can not be set in the config, it must be set in your startup
shell with export, or before running ytfzf such as:
<em>YTFZF_CHECK_VARS_EXISTS=0 ytfzf ...</em><br />
<em>default:</em>1</p>
</dd>
</dl>
</blockquote>
<p>State<br />
State values are <strong>NOT</strong> meant to be modified by the
user.</p>
<blockquote>
<dl>
<dt>$<strong>__is_submenu</strong></dt>
<dd>
<p>Whether or not the script is in a submenu.</p>
</dd>
<dt>$<strong>__is_fzf_preview</strong></dt>
<dd>
<p>Whether or not the script is running to display an fzf preview</p>
</dd>
<dt>__scrape_count</dt>
<dd>
<p>The current scrape count starting at 1.</p>
</dd>
</dl>
</blockquote>
<h2>FUNCTIONS</h2>
<p>Sometimes a variable is not good enough, instead functions should be
defined. To find the default value of these, check the source code by
searching for <em>function_exists
"&lt;function_you_are_looking_for&gt;"</em>.</p>
<p>Menu related functions</p>
<blockquote>
<dl>
<dt><strong>external_menu</strong>()</dt>
<dd>
<p>When $<strong>interface</strong> is <em>ext_menu</em>, call this
function instead of fzf.<br />
This function takes 1 argument, a prompt string.</p>
</dd>
<dt><strong>get_sort_by</strong>()</dt>
<dd>
<p>This function is called to get the value to sort by when
$<strong>is_sort</strong> is <em>1</em>.<br />
This function takes in a line in the form of <em>"title |channel
|duration |views |date |id"</em>.</p>
</dd>
<dt><strong>data_sort_fn</strong>()</dt>
<dd>
<p>This function sorts the data that is being piped into it.<br />
This function takes no arguments, all data is piped into it.</p>
</dd>
<dt><strong>custom_info_wait_action_&lt;text&gt;</strong>()</dt>
<dd>
<p>This function is called if an unknown $info_wait_action is given or
read.<br />
&lt;text&gt; should be replaced with the text wanted from
$info_wait_action, eg: <em>custom_info_wait_e</em>.<br />
This function takes no arguments.</p>
</dd>
<dt><strong>video_info_text</strong>()</dt>
<dd>
<p>This function prints the text for the selection menu.<br />
Must end with a new line,<br />
The url must be the last thing printed.<br />
This function takes no arguments, the relevant variables are listed
here:</p>
<pre><code>title
channel
duration
views
date
url</code></pre>
<p>It is recommended to check the script to see how each thing is
printed.</p>
</dd>
</dl>
<dl>
<dt><strong>thumbnail_video_info_text</strong>()</dt>
<dd>
<p>This function prints text in the preview area of fzf when thumbnails
are enabled.<br />
Everything can be printed however you like.<br />
This function takes no arguments, the relevant variables are listed
here:</p>
<pre><code>title
channel
duration
views
date
url</code></pre>
</dd>
</dl>
<dl>
<dt><strong>thumbnail_video_info_text_&lt;scraper&gt;</strong>()</dt>
<dd>
<p>This function is the same as thumbnail_video_info_text() for the
scraper specified.</p>
</dd>
<dt><strong>on_no_thumbnail</strong>()</dt>
<dd>
<p>This function is run when no thumbnail is found</p>
</dd>
<dt><strong>get_ueberzug_positioning_left</strong>()</dt>
<dd>
<p>This function sets the variables, $width, $height, $x, and $y. $x,
and $y, should represent cols and lines not pixels.<br />
These variables will be used to position and size the image in the fzf
preview when $fzf_preview_side is left.<br />
This function takes 2 arguments:</p>
<pre><code>max_width
max_height

get_ueberzug_positioning_right()
This function sets the variables, $width, $height, $x, and $y.
$x, and $y, should represent cols and lines not pixels.


These variables will be used to position and size the image in the fzf preview when $fzf_preview_side is right.


This function takes 2 arguments:
max_width
max_height

get_ueberzug_positioning_up()
This function sets the variables, $width, $height, $x, and $y.
$x, and $y, should represent cols and lines not pixels.


These variables will be used to position and size the image in the fzf preview when $fzf_preview_side is up.


This function takes 2 arguments:
max_width
max_height

get_ueberzug_positioning_down()
This function sets the variables, $width, $height, $x, and $y.
$x, and $y, should represent cols and lines not pixels.


These variables will be used to position and size the image in the fzf preview when $fzf_preview_side is down.


This function takes 2 arguments:
max_width
max_height

get_swayimg_positioning_left()
This function sets the variables, $x, $y, $img_w, and $img_h.
$x, and $y, should represent pixels.


These variables will be used to position and size the image in the fzf preview when $fzf_preview_side is left.


This function takes 8 arguments:
img_w
img_h
max_width
max_height
max_height
term_x
term_y
col_px_width
line_px_height

get_swayimg_positioning_right()
This function sets the variables, $x, $y, $img_w, and $img_h.
$x, and $y, should represent pixels.


These variables will be used to position and size the image in the fzf preview when $fzf_preview_side is right.


This function takes 8 arguments:
img_w
img_h
max_width
max_height
max_height
term_x
term_y
col_px_width
line_px_height

get_swayimg_positioning_up()
This function sets the variables, $x, $y, $img_w, and $img_h.
$x, and $y, should represent pixels.


These variables will be used to position and size the image in the fzf preview when $fzf_preview_side is up.


This function takes 8 arguments:
img_w
img_h
max_width
max_height
max_height
term_x
term_y
col_px_width
line_px_height

get_swayimg_positioning_down()
This function sets the variables, $x, $y, $img_w, and $img_h.
$x, and $y, should represent pixels.


These variables will be used to position and size the image in the fzf preview when $fzf_preview_side is down.


This function takes 8 arguments:
img_w
img_h
max_width
max_height
max_height
term_x
term_y
col_px_width
line_px_height

search_prompt_menu()
This function asks the user to make a search query, and sets the variable $_search to the query.


This function is called if ytfzf is started without a search. (and is using the default interface)


This function takes no arguments.

search_prompt_ext()
This function asks the user to make a search query, and sets the variable $_search to the query.


This function is called if ytfzf is started without a search. (and is using the -D flag)


This function takes no arguments.

search_prompt_scripting()
This function asks the user to make a search query, and sets the variable $_search to the query.


This function is called if ytfzf is started without a search. (and is using the -r, -a, or -A flag)


This function takes no arguments.

quick_menu()
This function should take user input and echo it back


This function is called with -f, and -q. Or any other time a generic menu is needed. (and the default interface is being used)


This function takes 1 argument, and takes input from stdin


1: The prompt to use.


stdin: the items to choose from (separated by new lines)

quick_menu_ext()
This function should do the same thing as quick_menu()


This function is called when quick_menu() would be called, but when -D is enabled.


This function takes 1 argument, and takes input from stdin


1: The prompt to use.


stdin: the items to choose from (separated by new lines)

quick_menu_scripting()
This function should do the same thing as quick_menu()


This function is called when quick_menu() would be called, but when -a, -r, or -A is enabled.


This function takes 1 argument, and takes input from stdin


1: The prompt to use.


stdin: the items to choose from (separated by new lines)

info_wait_prompt()
The prompt to use when info_wait is enabled.


This function takes no arguments.

info_wait_prompt_ext()
Same as info_wait_prompt() when -D is used.


This function takes no arguments.

info_wait_prompt_scripting()
Same as info_wait_prompt() when -S, -a, or -A is used.


This function takes no arguments.

info_wait_prompt_wrapper()
Call info_wait_prompt_&lt;interface_name&gt;


This function takes no arguments.

display_text()
Print text to stdandard out.


This function takes an unlimited number of arguments to print.

display_text_ext()
Print text to stdandard out.


This function takes an unlimited number of arguments to print.

display_text_scripting()
Print text to stdandard out.


This function takes an unlimited number of arguments to print.

display_text_wrapper()
Call display_text_&lt;interface_name&gt;


This function takes an unlimited number of arguments to print.


URL handlers

A URL handler is a function that handles the urls given,


URL handlers should take into account these modifier values,
$video_pref , 
$is_audio_only , 
and
$is_detach

Modifier variables will be piped into a URL handler to allow for URL handlers to be written in any language.


They will be piped in the order shown above separated by spaces.

multimedia_player()
The handler that is called by default.


This function opens either video_player() or audio_player() depending on whether or not


$is_audio_only (-m) is enabled.


This function takes in an unlimited amount of arguments, each of which is a link to a video.

video_player()
Plays the urls with a video player


This function takes in an unlimited amount of arguments, each of which is a link to a video.

audio_player()
Plays the urls with an audio player


This function takes in an unlimited amount of arguments, each of which is a link to a video.

downloader()
Downloads the urls


This function takes in an unlimited amount of arguments, each of which is a link to a video.

get_video_format_&lt;name&gt;()
A custom format selection screen


&lt;name&gt; should be the the wanted value of $format_selection_screen


This function should set ytdl_pref


This function takes all urls as separate arguments.

close_url_handler_&lt;name&gt;
&lt;name&gt; should be the name of the url handler with - replaced with _.


A function that happens after the url handler has finished playing.


The point of this function is to clean up anything that the url handler did.

after_close_url_handler
A function that happens after the url handler has finished playing, and after
close_url_handler_&lt;name&gt;
has happened.


If
is_detach
is
1
this function may be called immediately after
url_handler
opens.



Search History

handle_search_history()
This function handles appending the search to the given search file.


This function takes 2 arguments:
1
The search to write
2
The file to append to.

parse_search_hist_file()
This function should parse the search history file, and print out each search separated by new lines.


The search history file will be fed through stdin.



Misc


get_search_from_&lt;src&gt;()
If search_source is set to &lt;src&gt; this function will be called.
This function is expected to set the variable _search to a search query.


This function takes no arguments.

get_requested_info_&lt;name&gt;()
If &lt;name&gt; is in info_to_print this function will be run.


This function takes no arguments.

handle_playing_notifications()
This function sends a notification for the videos that are about to be played.


This function takes an unknown amount of urls as arguments.

post_scrape()
This function happens after all scraping is complete

post_scrape_&lt;extension-name&gt;()
Same as post_scrape() but for each extension

on_opt_parse()
This function gets called after an option is parsed, and sets variables based the options passed into it.
A non 0 exit code will override the default behavior of a specific option.


This function takes 4 arguments:
1
    The current option being parsed
2
    The current option argument being parsed
3
    The unmodified option being parsed.
    For an option such as -a, this value will be the same as $1.
    However, for every --long-option this value will be &quot;-&quot;.
4
    The unmodified option argument being parsed.
    For an option such as -c S, this value will be the same as $2.
    However, for every --long-option=value, this value will be -long-option=value.</code></pre>
<dl>
<dt><strong>on_opt_parse&lt;opt_name&gt;</strong>()</dt>
<dd>
<p>This function gets called before an option is parsed. A non 0 exit
code will override the default behavior of a specific option.<br />
This function takes 3 arguments:</p>
<dl>
<dt><em>1</em></dt>
<dd>
<p>The the optarg</p>
</dd>
<dt><em>2</em></dt>
<dd>
<p>The raw opt</p>
</dd>
<dt><em>3</em></dt>
<dd>
<p>The raw optarg</p>
</dd>
</dl>
</dd>
</dl>
<dl>
<dt><strong>on_post_set_vars</strong>()</dt>
<dd>
<p>This fnction gets called after all vars are set, and all opts are
parsed.<br />
This function takes no arguments.</p>
</dd>
<dt><strong>on_post_set_vars_&lt;ext_name&gt;</strong>()</dt>
<dd>
<p>Replace ext_name with the name of an extension (with - replaced with
_). This function is the same as <strong>on_post_set_vars</strong></p>
</dd>
<dt><strong>on_search</strong>()</dt>
<dd>
<p>This function gets called each time a website is scraped.<br />
This function takes 2 arguments:</p>
</dd>
</dl>
<pre><code>1
    The search query
2
    The current scrape</code></pre>
<dl>
<dt><strong>on_search_&lt;search_query&gt;</strong>()</dt>
<dd>
<p>This function gets called each time a website is scraped if the
current search matches &lt;search_query&gt;.<br />
This function takes 1 argument.</p>
<dl>
<dt><em>1</em></dt>
<dd>
<p>The current scrape</p>
</dd>
</dl>
</dd>
</dl>
<dl>
<dt><strong>on_clean_up</strong>()</dt>
<dd>
<p>This function is called when the script is cleaning up files from the
search, or when the script exits.<br />
This function takes no arguments.</p>
</dd>
<dt><strong>handle_custom_keypresses</strong>()</dt>
<dd>
<p>This function gets called in the internal handle_keypress() function.
This function should return 0 to not override the default
handle_keypress() function.<br />
This function takes 1 argument:</p>
</dd>
</dl>
<pre><code>1
    The key pressed.</code></pre>
<dl>
<dt><strong>handle_custom_post_keypresses</strong>()</dt>
<dd>
<p>This function gets called in the internal handle_post_keypress()
function, this function should return 0 to not override the default
handle_post_keypress() function.<br />
The job of this function is to undo the changes of the last
keypress.<br />
This function takes no arguments, it must get the keypress from
$keypress_file</p>
</dd>
<dt><strong>handle_keypress_*</strong>()</dt>
<dd>
<p>The name of this function should replace the "*" with the name of the
shortcut, eg: <em>alt_d</em><br />
in addition replace any "-" with "_".<br />
This function is called after handle_custom_keypresses() if it returned
0, and the shortcut is not a built-in shortcut.<br />
This function takes 0 arguments.</p>
</dd>
<dt><strong>handle_post_keypress_*</strong>()</dt>
<dd>
<p>The name of this function should replace the "*" with the name of the
shortcut, eg: <em>alt_d</em><br />
in addition replace any "-" with "_".<br />
This function is called after handle_custom_post_keypresses() if it
returned 0, and the shortcut is not a built-in shortcut.<br />
this function takes 0 arguments.</p>
</dd>
<dt><strong>handle_custom_action</strong>()</dt>
<dd>
<p>This function is called when an unknown action (as described in VIDEO
JSON FORMAT) is given.<br />
This function takes 1 argument:</p>
</dd>
</dl>
<pre><code>    The action.</code></pre>
<p><br />
Exit Codes:</p>
<blockquote>
<dl>
<dt><em>1</em></dt>
<dd>
<p>go back to menu</p>
</dd>
<dt><em>2</em></dt>
<dd>
<p>exit</p>
</dd>
</dl>
</blockquote>
</dd>
</dl>
</blockquote>
<h1>CUSTOM THUMBNAILS</h1>
<p>Custom thumbnails are located in $YTFZF_CUSTOM_THUMBNAILS_DIR. The
name of the image must be <em>&lt;video-id&gt;.jpg</em></p>
<p>To see an example, make a search with <em>ytfzf</em> and locate the
<em>thumbnails</em> folder in $cache_dir/search</p>
<p>Custom thumbnails are going to try to be loaded before the official
thumbnail.<br />
If a custom thumbnail, and the official thumbnail doesn't exist, ytfzf
will try to use <em>$YTFZF_CUSTOM_THUMBNAILS_DIR/YTFZF:DEFAULT.jpg
.</em></p>
<h1>VIDEO JSON FORMAT</h1>
<p>This is the format used for playlists, and custom scrapers.<br />
Videos should be objects in a list.</p>
<p>Required object keys:</p>
<pre><code>ID (string): a unique id to the video
url (string): the url to the video
title (string): the title of the video
scraper (string): The scraper that created the json (used for thumbnails)</code></pre>
<blockquote>
<pre><code>thumbs (string): a url to a thumbnail/image
channel (string): the channel name
duration (string): length of the video (standard: [HH:]MM:SS)
views (string): amount of views a video has
date (string): upload date (standard: date is relative to current day, eg: 3 days ago)
action (string): an action in the format of &quot;action [key=value key2=value2...]&quot;</code></pre>
</blockquote>
<p>Example JSON:</p>
<pre><code>[
    {
	&quot;ID&quot;: &quot;dQw4w9WgXcQ&quot;,
	&quot;url&quot;: &quot;https://www.youtube.com/watch?v=dQw4w9WgXcQ&quot;,
	&quot;title&quot;: &quot;definitely not never gonna give you up&quot;
    }
]</code></pre>
<h1>PLAYLISTS</h1>
<p>A playlist is a json file in the format of VIDEO JSON FORMAT, To
easily get the formatted json for a video, run <em>ytfzf -I VJ
&lt;search</em></p>
<h1>SORT NAMES</h1>
<p>A sort name is a function in your config file, or a shell script in
$YTFZF_SORT_NAMES_DIR that defines the following functions:<br />
<em>data_sort_fn()</em><br />
<em>get_sort_by()</em></p>
<h1>CUSTOM SCRAPERS</h1>
<p>Custom scrapers shell scripts located in
$YTFZF_CUSTOM_SCRAPERS_DIR.<br />
A scraper is responsible for scraping videos from a website and
APPENDING them to "$ytfzf_video_json_file".<br />
The shell script must be the same shell as your /bin/sh.</p>
<p>Other functions this script may define:</p>
<p><em>on_startup_&lt;name_of_scraper&gt;</em></p>
<blockquote>
<p>This function will be called when the scraper is sourced (which is
when the user asks for it).</p>
<p>This function takes no arguments.</p>
</blockquote>
<p><em>thumbnail_video_info_text_&lt;name_of_scraper&gt;</em></p>
<blockquote>
<p>This function shall print information for the thumbnails
interface.</p>
<p>This function is effectively the same as
thumbnail_video_info_text().</p>
</blockquote>
<p><em>scrape_next_page_&lt;scraper&gt;</em></p>
<blockquote>
<p>This function shall scrape more videos from &lt;scraper&gt;.</p>
<p>&lt;scraper&gt; should be the name put in the "scraper" attribute in
VIDEO JSON FORMAT</p>
<p>This function will happen if the user presses alt-p in fzf.</p>
<p>This function takes no arguments.</p>
</blockquote>
<p><em>handle_custom_action_&lt;action_name&gt;</em></p>
<blockquote>
<p>This function shall handle a custom action.</p>
<p>&lt;action_name&gt; should be the name of the action replacing any
"-" with "_".</p>
<p>This function takes 1 argument.</p>
<blockquote>
<dl>
<dt><em>1</em></dt>
<dd>
<p>The action arguments</p>
</dd>
</dl>
</blockquote>
<p>Exit Codes:</p>
<blockquote>
<dl>
<dt><em>1</em></dt>
<dd>
<p>go back to menu</p>
</dd>
<dt><em>2</em></dt>
<dd>
<p>exit</p>
</dd>
</dl>
</blockquote>
</blockquote>
<h1>CUSTOM INTERFACES</h1>
<p>Custom interfaces are shell scripts located in
$YTFZF_CUSTOM_INTERFACES_DIR.<br />
An interface is responsible for letting the user pick a video from
"$ytfzf_video_json_file", then writing the url(s) to
"$ytfzf_selected_urls"<br />
The shell script must be the same shell as your /bin/sh.<br />
In addition, the script must also define the function
<em>interface_&lt;name_of_interface&gt;</em><br />
With _ replacing -.<br />
This function could handle everything itself, or call another program
written in any language to handle it.</p>
<p>interface_&lt;name_of_interface&gt; will take a path to the json file
holding all data about all the videos as the first argument.<br />
The second argument will be a path to a file to store the selected url
in, separated by new lines.</p>
<p>Other functions the scraper may define:</p>
<dl>
<dt><em>search_prompt_menu_&lt;name_of_interface&gt;</em></dt>
<dd>
<p>This function should do the same thing as search_prompt_menu(). This
function takes no arguments.<br />
If this function is not defined, search_prompt_menu_ext() will be called
instead.</p>
</dd>
<dt><em>quick_menu_&lt;name_of_interface&gt;</em></dt>
<dd>
<p>This function should do the same thing as quick_menu(). This function
takes no arguments.<br />
If this function is not defined, quick_menu_ext() will be called
instead.</p>
</dd>
</dl>
<h1>THUMBNAIL VIEWERS</h1>
<p>Custom thumbnail viewers are programs in
$YTFZF_THUMBNAIL_VIEWERS_DIR. Arguments:</p>
<blockquote>
<dl>
<dt><em>1</em></dt>
<dd>
<p>An action, there are 3 actions, start, stop, view, no-img</p>
</dd>
<dt><em>2</em></dt>
<dd>
<p>The path to the thumbnail.</p>
</dd>
<dt><em>3</em></dt>
<dd>
<p>x position (in columns) of the image</p>
</dd>
<dt><em>4</em></dt>
<dd>
<p>y position (in lines) of the image</p>
</dd>
<dt><em>5</em></dt>
<dd>
<p>width of image (in columns)</p>
</dd>
<dt><em>6</em></dt>
<dd>
<p>height of image (in lines)</p>
</dd>
<dt><em>7</em></dt>
<dd>
<p>max width of image (in columns) (width already accounts for this)</p>
</dd>
<dt><em>8</em></dt>
<dd>
<p>max height of image (in lines) (height already accounts for this)</p>
</dd>
<dt><em>9</em></dt>
<dd>
<p>side of the terminal to display the image (x, y, width, height
already account for this)<br />
this will be either <em>up</em> <em>down</em> <em>left</em>
<em>right</em></p>
</dd>
</dl>
</blockquote>
<h1>EXTENSIONS</h1>
<p>Extensions are essentially extra config files that you can load in
your own config file.</p>
<p>Extensions should either be in $YTFZF_EXTENSIONS_DIR or
$YTFZF_SYSTEM_ADDON_DIR/extensions</p>
<p>An extension can do anything a config file can, this includes
modifying the default utility functions in ytfzf (which could break the
script)</p>
<p>To load an extension add <em>load_extension name-of-extension</em> to
$YTFZF_CONFIG_FILE</p>
