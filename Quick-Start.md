## Usage

Because Viewpager2 is not supported in android.support library, So BannerViewPager V3.0 is no longer support android support.library. If you are still using android.support library, please use [BannerViewPager v2.x](https://github.com/zhpanvip/BannerViewPager/tree/v_2.x)

### 1.Gradle dependency

Add it in your root build.gradle at the end of repositories:

```
allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}

```
Then Add the dependency

```
implementation 'com.github.zhpanvip:BannerViewPager:latestVersion'

```
 latestVersion:[![latestVersion](https://jitpack.io/v/zhpanvip/BannerViewPager.svg)](https://jitpack.io/#zhpanvip/BannerViewPager)

### 2.Add BannerViewPager in layout.xml

```
    <com.zhpan.bannerview.BannerViewPager
            android:id="@+id/banner_view"
            android:layout_width="match_parent"
            android:layout_margin="10dp"
            android:layout_height="160dp" />
```

### 3.The item layout of banner:
 **Attention:The layout width and height required "match_parent".Otherwise,the ViewPager2 will throws a IllegalStateException.**
```
    <RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <ImageView
            android:id="@+id/banner_image"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:scaleType="centerCrop" />

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_alignParentBottom="true"
            android:gravity="center_vertical">

            <TextView
                android:id="@+id/tv_describe"
                android:layout_width="wrap_content"
                android:layout_height="match_parent"
                android:layout_gravity="center_vertical"
                android:layout_marginStart="15dp"
                android:gravity="center_vertical"
                android:paddingTop="5dp"
                android:paddingBottom="5dp"
                android:textColor="#FFFFFF"
                android:textSize="16sp" />
        </LinearLayout>

    </RelativeLayout>
```

### 4.Extends BaseSimpleAdapter,and override methods

```
class SimpleAdapter : BaseSimpleAdapter<CustomBean>() {

    override fun bindData(holder: BaseViewHolder<CustomBean>, data: CustomBean?, position: Int, pageSize: Int) {
        val imageStart: ImageView = holder.findView(R.id.iv_logo)
        holder.setImageResource(R.id.banner_image, data!!.imageRes)
    }

    override fun createItemView(parent: ViewGroup, viewType: Int): View {
        return LayoutInflater.from(parent.context).inflate(R.layout.item_custom_view, parent, false)
    }
}

```

### 5.Use in Activity or Fragment:

  You can call create() method with no parameter，If fetching data asynchronously(for example,The data is from remote server or database):


 #### Kotlin Code

  ```
      private lateinit var mViewPager: BannerViewPager<CustomBean, NetViewHolder>
      ...

      private fun setupViewPager() {
              mViewPager = findViewById(R.id.banner_view)
              mViewPager.apply {
                  adapter = SimpleAdapter()
                  setAutoPlay(true)
                  setLifecycleRegistry(lifecycle)
                  setIndicatorStyle(IndicatorStyle.ROUND_RECT)
                  setIndicatorSliderGap(getResources().getDimensionPixelOffset(R.dimen.dp_4))
                  setIndicatorMargin(0, 0, 0, resources.getDimension(R.dimen.dp_100).toInt())
                  setIndicatorSlideMode(IndicatorSlideMode.SMOOTH)
                  setIndicatorSliderRadius(resources.getDimension(R.dimen.dp_3).toInt(), resources.getDimension(R.dimen.dp_4_5).toInt())
                  setIndicatorSliderColor(ContextCompat.getColor(this@WelcomeActivity, R.color.white),
                          ContextCompat.getColor(this@WelcomeActivity, R.color.white_alpha_75))
                  registerOnPageChangeCallback(object : ViewPager2.OnPageChangeCallback() {
                                       override fun onPageSelected(position: Int) {
                                           BannerUtils.log("position:$position")
                                       }
                                   })
              }.create()
          }

  ```

  While fetch data successfully,just need call refreshData() method to refresh:

  ```
      mViewPager.refreshData(data)
  ```

If fetching data synchronously，you can call create(List<T>) method with parameters.

 ```
      private lateinit var mViewPager: BannerViewPager<CustomBean, NetViewHolder>
      ...

      private fun setupViewPager() {
              mViewPager = findViewById(R.id.banner_view)
              mViewPager.apply {
                  adapter = HomeAdapter()
                  setAutoPlay(true)
                  setIndicatorStyle(IndicatorStyle.ROUND_RECT)
                  setIndicatorSliderGap(getResources().getDimensionPixelOffset(R.dimen.dp_4))
                  setIndicatorMargin(0, 0, 0, resources.getDimension(R.dimen.dp_100).toInt())
                  setIndicatorSlideMode(IndicatorSlideMode.SMOOTH)
                  setIndicatorSliderRadius(resources.getDimension(R.dimen.dp_3).toInt(), resources.getDimension(R.dimen.dp_4_5).toInt())
                  setIndicatorSliderColor(ContextCompat.getColor(this@WelcomeActivity, R.color.white),
                          ContextCompat.getColor(this@WelcomeActivity, R.color.white_alpha_75))
                  registerOnPageChangeCallback(object : ViewPager2.OnPageChangeCallback() {
                                       override fun onPageSelected(position: Int) {
                                           BannerUtils.log("position:$position")
                                       }
                                   })
              }.create(data)
          }

  ```

### 6.startLoop and stopLoop

***You can user setLifecycleRegistry(Lifecycle) method to instead of call stopLoop and startLoop in Activity or Fragment***

```

    mViewPager.setLifecycleRegistry(getLifecycle())

    // Equals the follwoing code.

    @Override
    protected void onPause() {
        if (mBannerViewPager != null)
                mBannerViewPager.stopLoop();
        super.onPause();
    }

    @Override
    protected void onResume() {
        super.onResume();
        if (mBannerViewPager != null)
            mBannerViewPager.startLoop();
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        if (mBannerViewPager != null)
            mBannerViewPager.stopLoop();
    }
```
