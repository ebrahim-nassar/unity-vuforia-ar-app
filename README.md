# تطبيق واقع معزز للصور التعليمية (Unity + Vuforia)

مشروع شخصي: تطبيق واقع معزز بيفتح محتوى على تارجت صورة.

## الفكرة

- تارجت صورة بتعرض فيديو على شاشة مسطحة فوق التارجت، مع زر تشغيل/إيقاف.
- تارجت تانية بتعرض نموذج ثلاثي الأبعاد (شخصية Mixamo) بأنيميشن، بيتشغل بزرار.
- الفيديو بيقف لوحده لما التارجت يختفي.

## الأدوات

Unity 2022.3 · Vuforia Engine · Mixamo · Canva (تصميم التارجتات) · Android (ARM64, IL2CPP)

## الحالة

- اشتغل كامل في وضع Play جوه Unity: الفيديو بيعرض على التارجت، الزر بيشغل ويوقف، والصوت بيقف لما التارجت يختفي.
- بناء ملف APK لسه متوقف على مشكلة Gradle في تحميل `com.android.application 7.4.2`.

## ملاحظات إعداد المشهد

- التسلسل: ARCamera > ImageTarget (قاعدة بيانات mariammarzook) > videocube + Canvas كإخوة.
- videocube: شاشة مسطحة، Video Player بـ Play On Awake مقفول، والسكربت `cinma1` عليه.
- Canvas: World Space، سكيل 0.01، و Event Camera = ARCamera.
- ImageTarget: Status Filter = Tracked، وحدث فقدان التارجت بيوقف الفيديو.
- لتكرار تارجت: Ctrl+D ثم تغيير Image Target والـ Video Clip.

## دليل مصور

https://files.instinct.com/aq0ylrw67ttn-unity-vuforia
