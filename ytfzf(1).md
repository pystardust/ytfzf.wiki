<h1>NAME</h1>
<p>ytfzf - search and play videos</p>
<h1>SYNOPSIS</h1>
<p><strong>ytfzf</strong> [<em>options</em>] [<em>search-query</em>]</p>
<p><strong>ytfzf</strong> [<em>options</em>] -</p>
<h1>DESCRIPTION</h1>
<p><strong>ytfzf</strong> is a POSIX script that helps you find videos from Youtube, Peertube or Odysee (without API) and opens/downloads them using mpv/youtube-dl.</p>
<h1>OPTIONS</h1>
<p>Information</p>
<blockquote>
<dl>
<dt><strong>-h</strong>, <strong>--help</strong></dt>
<dd><p>Show help text.</p>
</dd>
<dt><strong>--version</strong></dt>
<dd><p>Show ytfzf's version.</p>
</dd>
</dl>
</blockquote>
<p>How to play the selected videos.</p>
<blockquote>
<dl>
<dt><strong>-d</strong>, <strong>--download</strong></dt>
<dd><p>Download the selected videos. This can also be set in the config file with <strong>is_download</strong>.</p>
</dd>
<dt><strong>-m</strong>, <strong>--audio-only</strong></dt>
<dd><p>Play audio only. This can also be set in the config file with <strong>is_audio_only</strong>.</p>
</dd>
<dt><strong>-f</strong>, <strong>--formats</strong></dt>
<dd><p>Show available formats before proceeding. This can also be set in the config file with <strong>video_pref</strong>.</p>
</dd>
<dt><strong>--video-pref=pref</strong></dt>
<dd><p>Set the ytdl video format to pref. This can also be set in the config file with <strong>video_pref</strong>.</p>
</dd>
<dt><strong>--detach</strong></dt>
<dd><p>Detach the video player from the terminal. This can also be set in the config file with <strong>is_detach</strong>.</p>
</dd>
<dt><strong>--url-handler=handler</strong></dt>
<dd><p>The function/program to use as a url handler. This can also be set in the config file with <strong>url_handler</strong>.</p>
</dd>
<dt><strong>-I</strong> option</dt>
<dd><p>Instead of playing the selected videos, get information about them in the selected format. The available options are:</p>
<dl>
<dt><em>L</em>|<em>l</em>|<em>link</em></dt>
<dd><p>Print the URL of the selected videos.</p>
</dd>
<dt><em>VJ</em>|<em>vj</em>|<em>video-json</em></dt>
<dd><p>Prints the json of the selected videos.</p>
</dd>
<dt><em>J</em>|<em>j</em>|<em>json</em></dt>
<dd><p>Prints the json of all the videos in the search results.</p>
</dd>
<dt>F<em>|</em>f<em>|</em>format</dt>
<dd><p>Prints the video format being used.</p>
</dd>
<dt><em>R</em>|<em>r</em>|<em>raw</em></dt>
<dd><p>Prints the data of the selected videos, as appears in the menu.</p>
</dd>
</dl>
</dd>
</dl>
<dl>
<dt><strong>-L</strong></dt>
<dd><p>Alias for -I L</p>
</dd>
<dt><strong>--info-print-exit=<em>number</em></strong></dt>
<dd><p>Whether or not to exit after printing info requested with -I or -L. This can also be set in the config file with <strong>exit_on_info_to_print</strong>.</p>
</dd>
</dl>
</blockquote>
<p>Menu options</p>
<blockquote>
<dl>
<dt><strong>-l</strong>, <strong>--loop</strong></dt>
<dd><p>Reopen the menu when the video stops playing. This can also be set in the config file with <strong>is_loop</strong>.</p>
</dd>
<dt><strong>-s</strong>, <strong>--search-again</strong></dt>
<dd><p>After closing fzf make another search. This can also be set in the config file with <strong>search_again</strong>.</p>
</dd>
<dt><strong>-t</strong>, <strong>--show-thumbnails</strong></dt>
<dd><p>Show thumbnails. Doesn't work with <strong>-D</strong> or <strong>-H</strong>. This can also be set in the config file with <strong>show_thumbnails</strong>.</p>
</dd>
<dt><strong>--notify-playing</strong></dt>
<dd><p>Show notifications when a video is about to be played. This can also be set in the config file with <strong>notify_playing</strong>.</p>
</dd>
</dl>
<p><strong>--preview-side=side</strong></p>
<blockquote>
<p>The preview side in fzf. .PP Options:</p>
<blockquote>
<p><em>left</em></p>
<p><em>right</em></p>
<p><em>up</em></p>
<p><em>down</em></p>
</blockquote>
<p>This can also be changed in the config file with <strong>fzf_preview_side</strong>.</p>
</blockquote>
<dl>
<dt><strong>--fzf-opts=opts</strong></dt>
<dd><p>Opts to use for the non-thumbnail interface. This can also be changed in the config file with <strong>fzf_opts</strong>.</p>
</dd>
<dt><strong>--fzf-thumbnail-opts=opts</strong></dt>
<dd><p>Opts to use for the thumbnail interface. This can also be changed in the config file with <strong>fzf_thumbnail_opts</strong>.</p>
</dd>
</dl>
<p><strong>--thumb-viewer=program</strong></p>
<blockquote>
<p>Use program for displaying thumbnails.</p>
<p>Bulitin programs:</p>
<blockquote>
<dl>
<dt><em>chafa,</em>chafa-16,<em>chafa-tty</em></dt>
<dd><p>chafa, chafa with 16 colors, chafa with 4 colors.</p>
</dd>
<dt><em>catimg,</em>catimg-256</dt>
<dd><p>catimg, catimg with 256 colors.</p>
</dd>
<dt><em>display</em></dt>
<dd><p>Imagemagick's display module.</p>
</dd>
<dt><em>w3m</em></dt>
<dd><p>Uses a workaround to get w3m to work in fzf, may take up a lot of cpu.</p>
</dd>
<dt><em>imv</em></dt>
<dd><p>Good with tiling window managers</p>
</dd>
<dt><em>&lt;custom&gt;</em></dt>
<dd><p>Additional viewers can be put into $YTFZF_THUMBNAIL_VIEWERS_DIR.</p>
</dd>
</dl>
</blockquote>
<p>This can also be changed in the config file with <strong>thumbnail_viewer</strong>.</p>
</blockquote>
<dl>
<dt><strong>-D</strong>, <strong>--external-menu</strong></dt>
<dd><p>Use an external menu instead of fzf. The default is <em>dmenu</em>. This can also be set in the config file with <strong>interface="ext"</strong>.</p>
</dd>
<dt><strong>--interface=interface</strong></dt>
<dd><p>Use a custom interface script, which would be in $YTFZF_CUSTOM_INTERFACES_DIR. This can also be set in the config file with <strong>interface</strong>.</p>
</dd>
<dt><strong>--sort</strong></dt>
<dd><p>Sorts videos (after scraping) by upload date. This can also be set in the config file with <strong>is_sort</strong>.</p>
</dd>
<dt><strong>--sort-name=name</strong></dt>
<dd><p>Calls a function set in $YTFZF_CONFIG_FILE. Or sources a script in $YTFZF_SORT_NAMES_DIR (if it exists). See SORT NAMES in ytfzf(5) for more information.</p>
</dd>
</dl>
<p><strong>--fancy-subs</strong></p>
<blockquote>
<p>Whether or not to have a separator between each subscription. When this option is used it automatically disbables --sort as it will mess up this option.</p>
<p>This can also be set in the config file with <strong>fancy_subs</strong>.</p>
</blockquote>
<p><strong>--disable-submenus</strong></p>
<blockquote>
<p>Whether or not to disable submenus.</p>
<p>Submenus are the menus that happen after a playlist or channel (currently only supported by youtube/invidious) is selected</p>
<p>This can also be set in the config file with <strong>enable_submenus</strong>.</p>
</blockquote>
<p><strong>--submenu-opts=opts</strong></p>
<blockquote>
<p>The opts to use in the submenu.</p>
<p>This can also be set in the config file with <strong>submenu_opts</strong>.</p>
</blockquote>
<p><strong>--submenu-scraping-opts=opts</strong></p>
<blockquote>
<p>The opts to use for scraping in the submenu.</p>
<p>This can also be set in the config file with <strong>submenu_scraping_opts</strong>.</p>
</blockquote>
</blockquote>
<p>Auto selecting</p>
<blockquote>
<dl>
<dt><strong>-a</strong>, <strong>--auto-select</strong></dt>
<dd><p>Auto-play the first result,</p>
</dd>
<dt><strong>-A</strong>, <strong>--select-all</strong></dt>
<dd><p>Select all results.</p>
</dd>
<dt><strong>-r</strong>, <strong>--random-select</strong></dt>
<dd><p>Auto-play a random result,</p>
</dd>
<dt><strong>-n</strong>, <strong>--link-count=<em>number</em></strong></dt>
<dd><p>The <em>number</em> of videos to select with <strong>-a</strong> or <strong>-r</strong>.</p>
</dd>
</dl>
</blockquote>
<p>Scrapers</p>
<blockquote>
<p><strong>-c</strong> scrapers<strong>, </strong>--scrape=scrapers</p>
<blockquote>
<p>Set which scraper to use. Multiple scrapers can be separated by , The currently supported builtin scrapers are:</p>
<blockquote>
<dl>
<dt><em>youtube</em>|<em>Y</em></dt>
<dd><p>Scrapes invidious' api with a search query</p>
</dd>
<dt><em>youtube-channel</em></dt>
<dd><p>Scrapes a youtube channel with youtube</p>
</dd>
<dt><em>invidious-channel</em></dt>
<dd><p>Scrapes a youtube channel with $invidious_instance</p>
</dd>
</dl>
<p>When this scrape is active the search query is the link to a channel.</p>
<dl>
<dt><em>youtube-playlist</em>|<em>invidious-playlist</em></dt>
<dd><p>Scrapes a youtube playlist</p>
</dd>
</dl>
<p>When this scrape is active the search query is the link to a playlist.</p>
<dl>
<dt><em>youtube-trending</em>|<em>T</em></dt>
<dd><p>Scrapes invidious' api to get youtube trending.</p>
</dd>
</dl>
<blockquote>
<p>When this scrape is active the search query is the tab of trending to scrape.</p>
</blockquote>
<blockquote>
<p>Tabs:</p>
<blockquote>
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
</blockquote>
</blockquote>
<dl>
<dt><em>youtube-subscriptions</em>|<em>S</em>|<em>SI</em></dt>
<dd><p><em>SI</em> scrapes invidious for channels instead of youtube</p>
</dd>
<dt><em>peertube</em>|<em>P</em></dt>
<dd>
</dd>
<dt><em>odysee</em>|<em>lbry</em>|<em>O</em></dt>
<dd>
</dd>
<dt><em>history</em>|<em>H</em></dt>
<dd><p>(Only if $enable_hist is enabled)</p>
</dd>
<dt><em>url</em>|<em>U</em></dt>
<dd><p>Opens the url in the video player and exits</p>
</dd>
</dl>
</blockquote>
<p><strong>-H</strong>, <strong>--history</strong></p>
<blockquote>
<p>Alias for -c H.</p>
</blockquote>
<dl>
<dt><strong>--scrape+=scrapers</strong></dt>
<dd><p>Same as -c, but keeps the default scrape as well.</p>
</dd>
<dt><strong>--scraper-=scrapers</strong></dt>
<dd><p>Removes scraper from list of scrapers to use</p>
</dd>
<dt><strong>--force-youtube</strong></dt>
<dd><p>When using the <em>youtube</em> scraper, convert the invidious links to youtube links before playing/downloading.</p>
</dd>
</dl>
</blockquote>
<p>Scraper Options</p>
<blockquote>
<p>Currently, --video-duration, --type, --thumbnail-quality, and --features only applies to the scrape: youtube/Y</p>
<dl>
<dt><strong>-D</strong>, <strong>--external-menu</strong></dt>
<dd><p>Use an external menu instead of fzf. The default is <em>dmenu</em>. This can also be set in the config file with <strong>is_ext_menu</strong>.</p>
</dd>
<dt><strong>--pages=amount</strong></dt>
<dd><p>Amount of pages to scrape on youtube/invidious. This can also be set in the config file with <strong>pages_to_scrape</strong>.</p>
</dd>
</dl>
<p><strong>--max-threads=amount</strong></p>
<blockquote>
<p>Amount of threads that can be used to scrape youtube search, playlists, and channels. (this does not apply to the subscription scraper).</p>
<p>This can also be set in the config file with <strong>max_thread_count</strong>.</p>
</blockquote>
<p><strong>--single-threaded</strong></p>
<blockquote>
<p>Set the max_thread_count to 1, this has the same effect as making everything single threaded. (this does not apply to the subscription scraper).</p>
<p>This can also bet set in the config file with <strong>max_thread_count=1</strong>.</p>
</blockquote>
<dl>
<dt><strong>--odysee-video-count=amount</strong></dt>
<dd><p>Amount of videos to scrape on odysee. This can also be set in the config file with <strong>odysee_video_search_count</strong>.</p>
</dd>
</dl>
<p><strong>--nsfw</strong></p>
<blockquote>
<p>Whether or not to search for nsfw videos.</p>
<p>Only works with odysee/O This can also be set in the config file with <strong>nsfw</strong>.</p>
</blockquote>
<p><strong>--sort-by=sort</strong></p>
<blockquote>
<p>Works with youtube/Y and odysee/O.</p>
<p>To use a different sort for each scrape, use a "," to separate the sorts.</p>
<p>As apposed to --sort, this happens during the serach, not after. Results should sort by:</p>
<blockquote>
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
</blockquote>
<p>This can also be set in the config file with <strong>search_sort_by</strong>.</p>
</blockquote>
<p><strong>--upload-date=time-frame</strong></p>
<blockquote>
<p>Works with, youtube/Y and odysee/O</p>
<p>To use a different sort for each scrape, use a "," to separate the dates.</p>
<p>Search for videos within the last:</p>
<blockquote>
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
</blockquote>
<p>This can also be set in the config file with <strong>search_upload_date</strong>.</p>
</blockquote>
<dl>
<dt><strong>--video-duration=duration</strong></dt>
<dd><p>Whether or not to search for long or short videos. Possible options:</p>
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
<blockquote>
<p>This can also be set in the config file with <strong>search_video_duration</strong>.</p>
</blockquote>
<dl>
<dt><strong>--type=type</strong></dt>
<dd><p>The type of results to get.</p>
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
</dl>
<blockquote>
<p>This can also be set in the config file with <strong>search_result_type</strong>.</p>
</blockquote>
<dl>
<dt><strong>--thumbnail-quality=</strong>quality</dt>
<dd><p>Select the quality of the thumbnails. Available options:</p>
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
<dt><em>high</em></dt>
<dd>
</dd>
<dt><em>medium</em></dt>
<dd>
</dd>
<dt><em>default</em> (default)</dt>
<dd>
</dd>
<dt><em>start</em></dt>
<dd><p>The first frame of the video (low quality)</p>
</dd>
<dt><em>middle</em></dt>
<dd><p>The middle frame of the video (low quality)</p>
</dd>
<dt><em>end</em></dt>
<dd><p>The end frame of the video (low quality)</p>
</dd>
</dl>
</dd>
</dl>
<blockquote>
<p>This can also be set in the config file with <strong>thumbnail_quality</strong>.</p>
</blockquote>
<dl>
<dt><strong>--features=features</strong></dt>
<dd><p>The features to have on a video (comma separated).</p>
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
<blockquote>
<p>This can also be set in the config file with <strong>search_result_features</strong>.</p>
</blockquote>
<p><strong>--region</strong></p>
<blockquote>
<p>The region (country code) to search.</p>
<p>Supported by the scrapes youtube/Y, and youtube-trending/T</p>
</blockquote>
</blockquote>
<p>Miscelanious</p>
<blockquote>
<dl>
<dt><strong>--channel-link=link</strong></dt>
<dd><p>Converts channel links from 'https://youtube.com/c/name' to 'https://youtube.com/channel/id'</p>
</dd>
</dl>
<p><strong>-x</strong>, <strong>--history-clear=&lt;search|watch&gt;</strong></p>
<blockquote>
<p>Clear search and watch history (if -x or --history-clear is used)</p>
<p>To specify either search or watch history use --history-clear=&lt;search|watch&gt;</p>
</blockquote>
<dl>
<dt><strong>--keep-cache</strong></dt>
<dd><p>Whether or not to keep cache after <em>ytfzf</em> exists. This can also be set in the config file with <strong>keep_cache</strong>.</p>
</dd>
<dt><strong>--ytdl-opts=</strong>option</dt>
<dd><p>Pass command-line options to youtube-dl when downloading.</p>
<p>example: <strong>--ytdl-opts=</strong><em>'-o ~/Videos/%(title)s.%(ext)s'</em></p>
</dd>
</dl>
<p><strong>--ytdl-path=</strong>path</p>
<blockquote>
<p>Specify the path to youtube-dl or a fork of youtube-dl for downloading.</p>
<p>This can also be set in the config file with <strong>ytdl_path</strong>.</p>
</blockquote>
</blockquote>
</blockquote>
<h1>CONFIGURATION</h1>
<p>The default behaviour of <strong>ytfzf</strong> can be changed by modifying the config file. See <strong>ytfzf</strong>(5) for more information.</p>
<h1>ENVIRONMENT</h1>
<dl>
<dt><strong>$YTFZF_CONFIG_DIR</strong></dt>
<dd><p>The directory to store config files. The default is <em>$XDG_CONFIG_HOME/ytfzf (or ~/.config/ytfzf)</em></p>
</dd>
<dt><strong>$YTFZF_CONFIG_FILE</strong></dt>
<dd><p>The configuration file to use. The defualt is <em>$YTFZF_CONFIG_DIR/conf.sh</em></p>
</dd>
<dt><strong>$YTFZF_SUBSCRIPTIONS_FILE</strong></dt>
<dd><p>The subscriptions file to use. The deafult is <em>$YTFZF_CONFIG_DIR/subscriptions</em></p>
</dd>
<dt><strong>$YTFZF_THUMBNAIL_VIEWERS_DIR</strong></dt>
<dd><p>The directory to keep additional thumbnail viewers. The default is <em>$YTFZF_CONFIG_DIR/thumbnail-viewers</em></p>
</dd>
<dt><strong>$YTFZF_CUSTOM_SCRAPERS_DIR</strong></dt>
<dd><p>The directory to store custom scraper scripts in The default is <em>$YTFZF_CONFIG_DIR/scrapers</em></p>
</dd>
<dt><strong>$YTFZF_CUSTOM_INTERFACES_DIR</strong></dt>
<dd><p>The directory to store custom interface scripts in the default is <em>$YTFZF_CONFIG_DIR/interfaces</em></p>
</dd>
<dt><strong>$YTFZF_SORT_NAMES_DIR</strong></dt>
<dd><p>The directory to store custom sort-name scripts in the default is <em>$YTFZF_CONFIG_DIR/sort-names</em></p>
</dd>
<dt><strong>$cache_dir</strong></dt>
<dd><p>The directory to store cache the default is <em>$XDG_CACHE_HOME/ytfzf (or $HOME/.cache/ytfzf)</em></p>
</dd>
</dl>
<h1>FILES</h1>
<dl>
<dt><em>~/.config/ytfzf/conf.sh</em></dt>
<dd><p>The configuration file</p>
</dd>
<dt><em>~/.config/ytfzf/submenu-conf.sh</em></dt>
<dd><p>The submenu configuration file</p>
</dd>
<dt><em>~/.config/ytfzf/subscriptions</em></dt>
<dd><p>The subscriptions file.</p>
</dd>
<dt><em>~/.cache/ytfzf/watch_hist</em></dt>
<dd><p>Watch history (if $enable_hist is 1)</p>
</dd>
</dl>
<h1>CACHE</h1>
<p>Each instance of ytfzf has it's own directory in $cache_dir.</p>
<p>The structure of $cache_dir looks like this: (&lt;&gt; represents a placeholder, ? means optional)</p>
<blockquote>
<pre><code>$cache_dir
| -- watch_hist
| -- &lt;search&gt;-&lt;pid&gt;
|  | -- &lt;submenu-search&gt;-&lt;submenu-pid&gt;?
|  | -- thumbnails?
|  | -- tmp
|  |  | -- curl_config
|  |  | -- &lt;scrape&gt;.html
|  |  | -- &lt;scrape&gt;.json
|  |  | -- menu_keypress
|  |  | -- submenu.json?
|  | -- ids
|  | -- videos_json</code></pre>
</blockquote>
<p>An explanation of each directory/file:</p>
<blockquote>
<dl>
<dt><em>watch_hist</em></dt>
<dd><p>The watch history file.</p>
</dd>
</dl>
<p><em>&lt;search&gt;-&lt;pid&gt;</em></p>
<blockquote>
<p>An instance's parent folder.</p>
<p>If no search was given, it instead uses the name "SCRAPE-&lt;scrape&gt;-&lt;pid&gt;"</p>
</blockquote>
<dl>
<dt><em>&lt;submenu-search&gt;-&lt;submenu-pid&gt;</em></dt>
<dd><p>Created when a submenu is opened (eg: when a channel/playlist is selected)</p>
</dd>
<dt><em>submenu</em></dt>
<dd><p>The folder to hold information about the submenu, all subitems are the same as the parent equivelent.</p>
</dd>
<dt><em>thumbnails</em></dt>
<dd><p>Stores the thumbnails for the instance (only with -t).</p>
</dd>
<dt><em>tmp</em></dt>
<dd><p>Stores less importatnt temporarily used files.</p>
</dd>
<dt><em>curl_config</em></dt>
<dd><p>The configuration file for curl for downloading thumbnails (only with -t).</p>
</dd>
<dt><em>&lt;scrape&gt;.html</em></dt>
<dd><p>For scrapers that need to scrape websites, this is the output of curl.</p>
</dd>
<dt><em>&lt;scrape&gt;.json</em></dt>
<dd><p>The json scraped from a website.</p>
</dd>
<dt><em>menu_keypress</em></dt>
<dd><p>The key pressed in fzf</p>
</dd>
<dt><em>submenu.json</em></dt>
<dd><p>A temp json file used to store the video_json of links to be put into the submenu.</p>
</dd>
<dt><em>ids</em></dt>
<dd><p>The file that stores the id of each selected video.</p>
</dd>
</dl>
<p><em>videos_json</em></p>
<blockquote>
<p>The file that stores a json of all videos displayed in fzf.</p>
<p>This file is very helpful for making playlists as it is in the same format.</p>
</blockquote>
</blockquote>
<h1>AUTHOR</h1>
<p>Originally written by pystardust. &lt;<em>https://github.com/pystardust</em>&gt;</p>
<h1>BUGS</h1>
<p>Report bugs on github &lt;<em>https://github.com/pystardust/ytfzf/issues</em>&gt;</p>
<h1>SEE ALSO</h1>
<p><strong>ytfzf</strong>(5) <strong>youtube-dl</strong>(1), <strong>fzf</strong>(1) <strong>dmenu</strong>(1)</p>
<h1>COPYRIGHT</h1>
<p><strong>ytfzf</strong> is free software: you can redistribute it and/or modify it under the terms of the <em>GNU General Public License version 3</em> as published by the Free Software Foundation.</p>
<p><strong>ytfzf</strong> is distributed in the hope that it will be useful,but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.</p>
<p>You should have received a copy of the GNU General Public License along with <strong>ytfzf</strong>. If not, see &lt;<em>https://www.gnu.org/licenses/</em>&gt;.</p>
