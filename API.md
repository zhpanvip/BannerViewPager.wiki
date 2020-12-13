## Java API

| Methods | Description | Default |
|--|--|--|
| BannerViewPager\<T> setCanLoop(boolean) | set it's can loop | default value is true|
| BannerViewPager\<T> setAutoPlay(boolean) | set can auto play | default value is true|
| BannerViewPager\<T> setInterval(int) | set the interval of item switch |unit is millisecond，default value is 3000ms  |
| BannerViewPager\<T> setScrollDuration(int) | set item scroll duration |Unit is millisecond，default value is equals ViewPager2 item scroll time  |
| BannerViewPager\<T> setRoundCorner(int) | set round corner for BVP. equals setRoundRect method |Require SDK_INT>=LOLLIPOP  |
| BannerViewPager\<T> setOnPageClickListener(OnPageClickListener) | set a callback that when the item is clicked |  |
| BannerViewPager\<T> setAdapter(BaseBannerAdapter\<T, VH>) |set Adapter for BVP  |This method must be called，Otherwise,BVP will throw a NullPointerException|
| BannerViewPager\<T> setIndicatorVisibility(int) | indicator visibility |default is VISIBLE |
| BannerViewPager\<T> setIndicatorStyle(int) | set indicator style | enum(CIRCLE, DASH、ROUND_RECT) default value is CIRCLE  |
| BannerViewPager\<T> setIndicatorGravity(int) | set gravity of indicator |enum(CENTER、START、END),default value is CENTER |
| BannerViewPager\<T> setIndicatorColor(int,int) | set indicator slider color |default normalColor: "#8C6C6D72"，default checkedColor:"#8C18171C" |
| BannerViewPager\<T> setIndicatorSlideMode(int slideMode)  | set indicator slider mode | enum（NORMAL;SMOOTH;WORM;COLOR;SCALE），default value NORMAL  |
| BannerViewPager\<T> setIndicatorSliderRadius(int radius) | set indicator slider radius | default value is 4dp|
| BannerViewPager\<T> setIndicatorSliderRadius(int normalRadius,int checkRadius)  |set indicator slider radius  |  default value is 4dp |
| BannerViewPager\<T> setIndicatorSliderWidth(int) | set Indicator slider width |  default value is 8dp|
| BannerViewPager\<T> setIndicatorSliderWidth(int normalWidth, int checkWidth) | set indicator slider width| default value is 8dp |
| BannerViewPager\<T> setIndicatorHeight(int) | set indicator slider height | default value is normalIndicatorSliderWidth/2 |
| BannerViewPager\<T> setIndicatorSliderGap(int) | set space for indicator slider| default value is normalIndicatorSliderWidth|
| BannerViewPager\<T> setIndicatorView(IIndicator) | set custom indicator|Custom indicator must extends BaseIndicatorView or implements IIndicator |
| BannerViewPager\<T> setPageTransformer(ViewPager2.PageTransformer) | set page transformer,call this method will cover old transformer |  |
| BannerViewPager\<T> addPageTransformer(ViewPager2.PageTransformer) | add page transformer | supported v3.0.0 |
| BannerViewPager\<T> removeTransformer(ViewPager2.PageTransformer) | Remvoe page transformer | supported v3.0.0 |
| BannerViewPager\<T> setCurrentItem(int) | Set the currently selected page. | supported v2.3.5|
| int getCurrentItem() | return current position | Supported v2.3.5 |
| BannerViewPager\<T> setPageStyle(PageStyle) | set page style for BVP | supported v2.4.0 enum(MULTI_PAGE_SCALE;MULTI_PAGE_OVERLAP)|
| BannerViewPager\<T> setPageMargin(int) |  | supported v2.4.0 |
| BannerViewPager\<T> setIndicatorMargin(int left, int top, int right, int bottom) | set margin for indicator | supported v2.4.1 |
| BannerViewPager\<T> registerOnPageChangeCallback(OnPageChangeListener) | Set a callback that will be invoked whenever the page changes or is incrementally scrolled. |  |
| BannerViewPager\<T> setRoundRect(int) | set round corner for BVP| Require SDK_INT>=LOLLIPOP |
| BannerViewPager\<T> setOrientation(int) | Sets the orientation of the BVP| support in v3.0.0 {@link #ORIENTATION_HORIZONTAL} or {@link #ORIENTATION_VERTICAL} |
| BannerViewPager\<T> setUserInputEnabled(int) | Enable or disable user initiated scrolling | |
| BannerViewPager\<T> setLifecycleRegistry(Lifecycle) | Add lifecycle for BVP, | |
| void startLoop() |start loop | Don't need call this method while init BVP |
| void stopLoop() | Stop loop | |
| List\<T> getData() | return data in BVP |  |
| void create(List<T> list) |Create BannerViewPager with data  | If data has fetched while you setup BannerViewPager,you can call this method |
| void create() |Create BannerViewPager with no data  | You can call this，If fetching data asynchronously(for example,The data is from remote server or database).While fetch data successfully,just need call refreshData() method to refresh |
| void refreshData(List<T>) | Refresh if data is update  | Supported in v3.1.0 |

### Attributes in xml.

| Attributes | format | description |
|--|--|--|
| bvp_interval | integer | set the interval of item switch |
| bvp_scroll_duration | integer | set item scroll duration|
| bvp_can_loop | boolean| set BVP can cycle  |
| bvp_auto_play | boolean | set BVP can auto play  |
| bvp_indicator_checked_color | color | set checked color for indicator slider |
| bvp_indicator_normal_color | color | set normal color for indicator slider |
| bvp_indicator_radius | dimension | if it's circle style the value is radius of circle,if the indicator style is DASH or ROUND_RECT the value is width/2   |
| bvp_round_corner| dimension  | set round corner for BVP |
| bvp_page_margin | dimension | set item margin |
| bvp_reveal_width | dimension | it's only used when the page style is MULTI_PAGE_SCALE/MULTI_PAGE_OVERLAP,the value is two side item reveal width  |
| bvp_indicator_style | enum | indicator style(circle/dash/round_rect)  |
| bvp_indicator_slide_mode | enum | indicator slide mode(normal;smooth;worm;color;scale) |
| bvp_indicator_gravity | enum | indicator gravity(center/start/end) |
| bvp_page_style | enum | page style(normal/multi_page/multi_page_overlap/multi_page_scale) |
| bvp_indicator_visibility| enum | indicator visibility(visible/gone/invisible) |