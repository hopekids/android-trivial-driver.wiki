<h1 dir="rtl" align="right">
راهنمای پرداخت درون برنامه ای
</h1>

<p dir="rtl" align="right">
این راهنما در نه گام حداقل کارهای لازم برای پیاده‌سازی و راه‌اندازی پرداخت درون‌برنامه‌ای در بازی شما را توضیح می‌دهد.
پیاده‌سازی این بخش به کمک کلاس‌های کمکی انجام شده است که در پوشهٔ util مربوط به پروژهٔ مثال android-trivial-driver قرار دارند. این کلاس‌ها کار شما را برای راه‌اندازی سریع پرداخت درون‌برنامه‌ای، مدیریت درخواست‌های پرداخت درون‌برنامه‌ای از thread اصلی برنامه‌ و… راحت‌تر می‌کنند.
</p>

<h2 dir="rtl" align="right">
یک: برنامه‌ای ساده برای پرداخت درون برنامه‌ای
</h2>

<p dir="rtl" align="right">
خوب است که همیشه با مثالی شروع کنیم و با بازی با اجزای آن کار را جلو ببریم. این مثال که از سوی گوگل ارائه شده است TrivialDrive نام دارد و نمونهٔ مناسبی برای درک مفاهیم پایه‌ای پرداخت درون‌برنامه‌ای و دسترسی به فایل‌های لازم برای کپی کردن در محیط توسعه است (گام 2 را ببینید).
سورس کد کامل این برنامه را می‌توانید 
<a href="https://github.com/hopekids/android-trivial-driver">از اینجا</a> مشاهده کنید.
</p>

<h2 dir="rtl" align="right">
دو: کتابخانه
</h2>

<p dir="rtl" align="right">
فایل IInAppBillingService.aidl و پوشهٔ util از کد مثال را به پروژهٔ خود اضافه کنید. حواستان باشد که نام بستهٔ فایل‌های درون پوشهٔ util را با توجه به محل جدیدشان چنانچه لازم است ویرایش و به‌روز کنید. در انتهای این کار ساختار پوشه‌بندی پروژهٔ شما در android studio باید شبیه تصویر زیر باشد. 
</p>

![project structure](https://github.com/hopekids/android-trivial-driver/blob/master/screenshots/Utils.png)

<h2 dir="rtl" align="right">
سه: مجوز دسترسی
</h2>

<p dir="rtl" align="right">
این کد را به فایل AndroidManifest.xml بازی خود اضافه کنید:
</p>

`<uses-permission android:name="ir.sadad.bami.vending.BILLING" />`

<h2 dir="rtl" align="right">
چهار: محصول
</h2>

<p dir="rtl" align="right">
بازی خود را برای واحد پشتیبانی اپلیکیشن هپ کیدز ارسال نموده و متنظر نتیجه از جانب تیم پشتیبانی باقی بمانید. در صورت تایید اپلیکیشن, به شما کد rsa پروژه ارسال خواهد شد. 
</p>

<h2 dir="rtl" align="right">
پنج: متغیرها
</h2>

<p dir="rtl" align="right">
پیش از صدا زدن متد onCreate مربوط به activity ای که فروش محصول‌ درون‌برنامه‌ای را انجام می‌دهد، متغیرهای زیر را تعریف کنید و مقادیر پیش‌فرض مناسبی برای آن‌ها تعیین کنید:
</p>


```java    
    // Debug tag, for logging
    static final String TAG = "";
    
    // SKUs for our products: the premium upgrade (non-consumable)`
    static final String SKU_PREMIUM = "";`
    
    // Does the user have the premium upgrade?`
    boolean mIsPremium = false;
    
    // (arbitrary) request code for the purchase flow
    static final int RC_REQUEST = ;
    
    // The helper object
    IabHelper mHelper;
```

<h2 dir="rtl" align="right">
شش: onCreate
</h2>

<p dir="rtl" align="right">
به متد onCreate مربوط به activity ای که فروش محصول‌ درون‌برنامه‌ای را انجام می‌دهد، کدهای زیر را اضافه کنید:
</p>

```java
String base64EncodedPublicKey = "";
// You can find it in your Bazinama Plus console, in the Dealers section.
// It is recommended to add more security than just pasting it in your source code;
mHelper = new IabHelper(this, base64EncodedPublicKey);

Log.d(TAG, "Starting setup.");
mHelper.startSetup(new IabHelper.OnIabSetupFinishedListener() {
	public void onIabSetupFinished(IabResult result) {
		Log.d(TAG, "Setup finished.");

		if (!result.isSuccess()) {
			// Oh noes, there was a problem.
			Log.d(TAG, "Problem setting up In-app Billing: " + result);
		}
		// Hooray, IAB is fully set up!
		mHelper.queryInventoryAsync(mGotInventoryListener);
	}
});			
```

<h2 dir="rtl" align="right">
هفت: کدهای مثال مربوط به listenerها
</h2>

<p dir="rtl" align="right">
کدهای داخل پوشهٔ util کارهای مشترک بین بازی هایی که از طریق پرداخت درون‌برنامه‌ای کالا می‌فروشند را انجام می‌دهند. برای زمانی که این کدها چک‌های لازم را انجام داده‌اند و دیگر نوبت اقدامی توسط برنامه‌نویس است، لازم است که listenerهایی بنویسید تا به موقع وارد عمل شوند. در کد زیر listener اول زمانی استفاده می‌شود که بازی نما پلاس فهرست خریدهای مصرف نشدهٔ کاربر را باز می‌گرداند و listener دوم زمانی که یک خرید به اتمام می‌رسد فراخوانی خواهد شد.
</p>

```java
IabHelper.QueryInventoryFinishedListener mGotInventoryListener = new IabHelper.QueryInventoryFinishedListener() {
	public void onQueryInventoryFinished(IabResult result, Inventory inventory) {
		Log.d(TAG, "Query inventory finished.");
		if (result.isFailure()) {
			Log.d(TAG, "Failed to query inventory: " + result);
			return;
		}
		else {
			Log.d(TAG, "Query inventory was successful.");
			// does the user have the premium upgrade?
			mIsPremium = inventory.hasPurchase(SKU_PREMIUM);

			// update UI accordingly

			Log.d(TAG, "User is " + (mIsPremium ? "PREMIUM" : "NOT PREMIUM"));
		}

		Log.d(TAG, "Initial inventory query finished; enabling main UI.");
	}
};

IabHelper.OnIabPurchaseFinishedListener mPurchaseFinishedListener = new IabHelper.OnIabPurchaseFinishedListener() {
	public void onIabPurchaseFinished(IabResult result, Purchase purchase) {
		if (result.isFailure()) {
			Log.d(TAG, "Error purchasing: " + result);
			return;
		}
		else if (purchase.getSku().equals(SKU_PREMIUM)) {
			// give user access to premium content and update the UI
		}
	}
};

@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
	super.onActivityResult(requestCode, resultCode, data);

	Log.d(TAG, "onActivityResult(" + requestCode + "," + resultCode + "," + data);

	// Pass on the activity result to the helper for handling
	if (!mHelper.handleActivityResult(requestCode, resultCode, data)) {
		super.onActivityResult(requestCode, resultCode, data);
	} else {
		Log.d(TAG, "onActivityResult handled by IABUtil.");
	}
}            
```

<h2 dir="rtl" align="right">
هشت: کد مثال فرستادن کاربر برای مصرف کردن ستاره
</h2>

<p dir="rtl" align="right">
این کد کاربر را به صفحهٔ مصرف کردن در اپلیکشن هپ کیدز می‌فرستد. وقتی کاربر از هپ برگردد، بازی شما به کمک کد mPurchaseFinishedListener خبردار می‌شود.
</p>

`mHelper.launchPurchaseFlow(this, SKU_PREMIUM, RC_REQUEST, mPurchaseFinishedListener, "payload-string");`

<h2 dir="rtl" align="right">
نه: onDestroy
</h2>

<p dir="rtl" align="right">
در زمان اتمام عمر activity، اتصال خود را از سرویس قطع کنید:
</p>

```java
@Override
public void onDestroy() {
	super.onDestroy();
	if (mHelper != null) mHelper.dispose();
	mHelper = null;
}
```

<p dir="rtl" align="right">
کار شما در این مرحله تمام است. فقط منتظر بمانید که هپ کیدز آخرین نسخهٔ apk شما را بر روی سِرورهایش قرار دهد.
</p>









