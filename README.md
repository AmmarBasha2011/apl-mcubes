# مكتبة mcubes للغة APL

مكتبة mcubes للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `mcubes`.

## التثبيت

```
عمار مكتبة تحميل mcubes
```

أو من داخل مشروعك:

```apl
استورد mcubes
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `mcubes`، فلازم تكون متسطبة:

```
pip install pymcubes
```

## الكلمات اللي بتضيفها

**13 عنصراً عربياً** (الدوال: 11، الثوابت: 2).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مكوبيس_سموثينج_سموث` | `mcubes.smoothing.smooth` | دالة |
| `مكوبيس_سموثينج_سموث_جاوسيان` | `mcubes.smoothing.smooth_gaussian` | دالة |
| `مكوبيس_سموثينج_سموث_كونسترينيد` | `mcubes.smoothing.smooth_constrained` | دالة |
| `مكوبيس_سموثينج_سيجنيد_ديستانك_فونكتيون` | `mcubes.smoothing.signed_distance_function` | دالة |
| `مكوبيس_نومبي_سموثينج_سولف_جاكوبي` | `mcubes.numpy_smoothing.solve_jacobi` | دالة |
| `مكوبيس_نومبي_سموثينج_سيجنيد_ديستانك_فونكتيون` | `mcubes.numpy_smoothing.signed_distance_function` | دالة |
| `مكوبيس_نومبي_سموثينج_نومبي_سموث` | `mcubes.numpy_smoothing.numpy_smooth` | دالة |
| `مكوبيس_نومبي_سموثينج_ينيرجي` | `mcubes.numpy_smoothing.energy` | دالة |
| `مكوبيس_يكسبورتير_يكسبورت_ميش` | `mcubes.exporter.export_mesh` | دالة |
| `مكوبيس_يكسبورتير_يكسبورت_وبج` | `mcubes.exporter.export_obj` | دالة |
| `مكوبيس_يكسبورتير_يكسبورت_وف` | `mcubes.exporter.export_off` | دالة |
| `مكوبيس_نومبي_سموثينج_جاكوبي_D_2D` | `mcubes.numpy_smoothing.JACOBI_D_2D` | ثابت |
| `مكوبيس_نومبي_سموثينج_جاكوبي_D_3D` | `mcubes.numpy_smoothing.JACOBI_D_3D` | ثابت |
