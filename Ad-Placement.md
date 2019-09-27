# Ads System

PTG site uses the following WP files, plugins, and third party services to deliver ads:

1. Google Ad Manager (GAM) - this our ad management platform. It allows us to create ad units, ad placements (groups), creative, and target it to various pages using GAM variables. **For each ad placement**, GAM generates two blocks of code. The first loads GAM service code, then code that defines the ad placement (both javascript). The second code block is placed in the view where we want the ad to display, and it references the matching id specified in the header code.

2. Some pages have multiple ads, but not all of them are necessarily placing.

3. Some ads deliver on both desktop and mobile, some are exclusive to desktop or mobile. This is controlled using Advanced Ads settings for each ad.

4. We also currently have a partner ad placement. This also uses GAM, but it is not an account that we have access to - we simply place the code in the agreed upon view/widget.

5. The GAM code that delivers to the head is conditionally placed using PHP in our theme's header.php file

6. We are currently using Advanced Ads to place most ad units (the second code block for each placement)

7. The exception to this is our theme's sidebar.php, which uses conditional php to deliver placement code only for the "pages" post_type. The reason for this is that I have yet to find a configuration for advanced ads that delivers as expected.

## Ad placement locations:

### Homepage ( path: / )
- homepage-300x600 [sizes: [300x600], devices: [desktop, mobile]] 

### Events Calendar ( path: /events )

- Marcus Ad (partner GAM) [sizes: [300x250], devices: [desktop], status: active] 
- cal_right_rail_primary_300_250 [sizes: [300x250], devices: [desktop], status: active]
- cal_right_rail_secondary_300_250 [sizes: [300x250, 300x600], devices: [desktop], status: active]
- cal_right_rail_tertiary_300_100 [sizes: [300x100, 300x250, 300x600], devices: [desktop], status: no placements]

### Single Event ( path: /event/eventname2020 )

- show_right_rail_300_350 [sizes: [300x250], devices: [desktop], status: active]

### Pages ( path: /pagename )
As of 20190927 places using sidebar.php

- page_sidebar_300x250 [sizes: [300x250, 300x600], devices: [desktop, mobile], status: active]

### Mobile Footer (path: every page)

- small_mobile_sticky_ad_footer_320_50 [sizes: [320x50], devices: [mobile], status: active]