Last updated: 2026-12-04

# مكتبة pyserde للغة APL

مكتبة serde للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `serde`.

## التثبيت

```
عمار مكتبة تحميل pyserde
```

أو من داخل مشروعك:

```apl
استورد serde
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `serde`، فلازم تكون متسطبة:

```
pip install pyserde
```

## الكلمات اللي بتضيفها

**245 عنصراً عربياً** (الدوال: 227، الثوابت: 18).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `سيرد_بيكل_إلى_بيكل` | `serde.pickle.to_pickle` | دالة |
| `سيرد_بيكل_بيكل_ديسيرياليزير` | `serde.pickle.PickleDeserializer` | دالة |
| `سيرد_بيكل_بيكل_ديسيرياليزير_ديسيرياليز` | `serde.pickle.PickleDeserializer.deserialize` | دالة |
| `سيرد_بيكل_بيكل_سيرياليزير` | `serde.pickle.PickleSerializer` | دالة |
| `سيرد_بيكل_بيكل_سيرياليزير_سيرياليز` | `serde.pickle.PickleSerializer.serialize` | دالة |
| `سيرد_بيكل_فروم_بيكل` | `serde.pickle.from_pickle` | دالة |
| `سيرد_تومل_إلى_تومل` | `serde.toml.to_toml` | دالة |
| `سيرد_تومل_تومل_ديسيرياليزير` | `serde.toml.TomlDeserializer` | دالة |
| `سيرد_تومل_تومل_ديسيرياليزير_ديسيرياليز` | `serde.toml.TomlDeserializer.deserialize` | دالة |
| `سيرد_تومل_تومل_سيرياليزير` | `serde.toml.TomlSerializer` | دالة |
| `سيرد_تومل_تومل_سيرياليزير_سيرياليز` | `serde.toml.TomlSerializer.serialize` | دالة |
| `سيرد_تومل_فروم_تومل` | `serde.toml.from_toml` | دالة |
| `سيرد_جسون_إلى_جسون` | `serde.json.to_json` | دالة |
| `سيرد_جسون_جسون_دومبس` | `serde.json.json_dumps` | دالة |
| `سيرد_جسون_جسون_ديسيرياليزير` | `serde.json.JsonDeserializer` | دالة |
| `سيرد_جسون_جسون_ديسيرياليزير_ديسيرياليز` | `serde.json.JsonDeserializer.deserialize` | دالة |
| `سيرد_جسون_جسون_سيرياليزير` | `serde.json.JsonSerializer` | دالة |
| `سيرد_جسون_جسون_سيرياليزير_سيرياليز` | `serde.json.JsonSerializer.serialize` | دالة |
| `سيرد_جسون_جسون_لودس` | `serde.json.json_loads` | دالة |
| `سيرد_جسون_ديسيرياليز_جسون_أرقام` | `serde.json.deserialize_json_numbers` | دالة |
| `سيرد_جسون_فروم_جسون` | `serde.json.from_json` | دالة |
| `سيرد_دي_إلى_ارج` | `serde.de.to_arg` | دالة |
| `سيرد_دي_إلى_تكرار_ارج` | `serde.de.to_iter_arg` | دالة |
| `سيرد_دي_افتراضي_ديسيرياليزير` | `serde.de.default_deserializer` | دالة |
| `سيرد_دي_جد_جلوبال_كلاس_ديسيرياليزير` | `serde.de.find_global_class_deserializer` | دالة |
| `سيرد_دي_جلب_كنون_فيلدس` | `serde.de.get_known_fields` | دالة |
| `سيرد_دي_دي_فيلد` | `serde.de.DeField` | دالة |
| `سيرد_دي_دي_فيلد_بيانات_ور` | `serde.de.DeField.data_or` | دالة |
| `سيرد_دي_دي_فيلد_قيمة_فيلد` | `serde.de.DeField.value_field` | دالة |
| `سيرد_دي_دي_فيلد_مفتاح_فيلد` | `serde.de.DeField.key_field` | دالة |
| `سيرد_دي_ديسيرياليز` | `serde.de.deserialize` | دالة |
| `سيرد_دي_ديسيرياليزير` | `serde.de.Deserializer` | دالة |
| `سيرد_دي_ديسيرياليزير_ديسيرياليز` | `serde.de.Deserializer.deserialize` | دالة |
| `سيرد_دي_ديفيلدس` | `serde.de.defields` | دالة |
| `سيرد_دي_ريندير_اتحاد_فونك` | `serde.de.render_union_func` | دالة |
| `سيرد_دي_ريندير_فروم_تكرار` | `serde.de.render_from_iter` | دالة |
| `سيرد_دي_ريندير_فروم_قاموس` | `serde.de.render_from_dict` | دالة |
| `سيرد_دي_ريندير_ليتيرال_فونك` | `serde.de.render_literal_func` | دالة |
| `سيرد_دي_رينديرابل` | `serde.de.renderable` | دالة |
| `سيرد_دي_رينديرير` | `serde.de.Renderer` | دالة |
| `سيرد_دي_رينديرير_اتحاد_فونك` | `serde.de.Renderer.union_func` | دالة |
| `سيرد_دي_رينديرير_افتراضي` | `serde.de.Renderer.default` | دالة |
| `سيرد_دي_رينديرير_بريميتيف` | `serde.de.Renderer.primitive` | دالة |
| `سيرد_دي_رينديرير_داتاكلاس` | `serde.de.Renderer.dataclass` | دالة |
| `سيرد_دي_رينديرير_ديكوي` | `serde.de.Renderer.deque` | دالة |
| `سيرد_دي_رينديرير_ريندير` | `serde.de.Renderer.render` | دالة |
| `سيرد_دي_رينديرير_صف` | `serde.de.Renderer.tuple` | دالة |
| `سيرد_دي_رينديرير_ضبط` | `serde.de.Renderer.set` | دالة |
| `سيرد_دي_رينديرير_قائمة` | `serde.de.Renderer.list` | دالة |
| `سيرد_دي_رينديرير_قاموس` | `serde.de.Renderer.dict` | دالة |
| `سيرد_دي_رينديرير_قاموس_مفتاح` | `serde.de.Renderer.dict_key` | دالة |
| `سيرد_دي_رينديرير_ك_تور` | `serde.de.Renderer.c_tor` | دالة |
| `سيرد_دي_رينديرير_ك_تور_ويث_تشيك` | `serde.de.Renderer.c_tor_with_check` | دالة |
| `سيرد_دي_رينديرير_كاونتير` | `serde.de.Renderer.counter` | دالة |
| `سيرد_دي_رينديرير_كوستوم_فيلد_ديسيرياليزير` | `serde.de.Renderer.custom_field_deserializer` | دالة |
| `سيرد_دي_رينديرير_كوستوم_كلاس_ديسيرياليزير` | `serde.de.Renderer.custom_class_deserializer` | دالة |
| `سيرد_دي_رينديرير_ليتيرال` | `serde.de.Renderer.literal` | دالة |
| `سيرد_دي_رينديرير_وبت` | `serde.de.Renderer.opt` | دالة |
| `سيرد_دي_رينديرير_ينوم` | `serde.de.Renderer.enum` | دالة |
| `سيرد_دي_سيرد_ليجاسي_كوستوم_كلاس_ديسيرياليزير` | `serde.de.serde_legacy_custom_class_deserializer` | دالة |
| `سيرد_دي_فروم_صف` | `serde.de.from_tuple` | دالة |
| `سيرد_دي_فروم_قاموس` | `serde.de.from_dict` | دالة |
| `سيرد_دي_فروم_وبج` | `serde.de.from_obj` | دالة |
| `سيرد_دي_هل_داتاكلاس_ويثاوت_دي` | `serde.de.is_dataclass_without_de` | دالة |
| `سيرد_دي_هل_ديسيرياليزابل` | `serde.de.is_deserializable` | دالة |
| `سيرد_دي_ينير_فيلد` | `serde.de.InnerField` | دالة |
| `سيرد_سقلالتشيمي_هل_سقلالتشيمي_ينسبيكتابل` | `serde.sqlalchemy.is_sqlalchemy_inspectable` | دالة |
| `سيرد_سي_L_رينديرير` | `serde.se.LRenderer` | دالة |
| `سيرد_سي_L_رينديرير_ريندير` | `serde.se.LRenderer.render` | دالة |
| `سيرد_سي_L_رينديرير_سطّح` | `serde.se.LRenderer.flatten` | دالة |
| `سيرد_سي_أضف_فيلد_سيرياليزيرس_إلى_سكوب` | `serde.se.add_field_serializers_to_scope` | دالة |
| `سيرد_سي_إلى_صف` | `serde.se.to_tuple` | دالة |
| `سيرد_سي_إلى_قاموس` | `serde.se.to_dict` | دالة |
| `سيرد_سي_إلى_وبج` | `serde.se.to_obj` | دالة |
| `سيرد_سي_استوبل` | `serde.se.astuple` | دالة |
| `سيرد_سي_اسديكت` | `serde.se.asdict` | دالة |
| `سيرد_سي_افتراضي_سيرياليزير` | `serde.se.default_serializer` | دالة |
| `سيرد_سي_جد_جلوبال_كلاس_سيرياليزير` | `serde.se.find_global_class_serializer` | دالة |
| `سيرد_سي_ريندير_إلى_صف` | `serde.se.render_to_tuple` | دالة |
| `سيرد_سي_ريندير_إلى_قاموس` | `serde.se.render_to_dict` | دالة |
| `سيرد_سي_ريندير_اتحاد_فونك` | `serde.se.render_union_func` | دالة |
| `سيرد_سي_رينديرير` | `serde.se.Renderer` | دالة |
| `سيرد_سي_رينديرير_اتحاد_فونك` | `serde.se.Renderer.union_func` | دالة |
| `سيرد_سي_رينديرير_بريميتيف` | `serde.se.Renderer.primitive` | دالة |
| `سيرد_سي_رينديرير_داتاكلاس` | `serde.se.Renderer.dataclass` | دالة |
| `سيرد_سي_رينديرير_ديكوي` | `serde.se.Renderer.deque` | دالة |
| `سيرد_سي_رينديرير_ريندير` | `serde.se.Renderer.render` | دالة |
| `سيرد_سي_رينديرير_صف` | `serde.se.Renderer.tuple` | دالة |
| `سيرد_سي_رينديرير_ضبط` | `serde.se.Renderer.set` | دالة |
| `سيرد_سي_رينديرير_قائمة` | `serde.se.Renderer.list` | دالة |
| `سيرد_سي_رينديرير_قاموس` | `serde.se.Renderer.dict` | دالة |
| `سيرد_سي_رينديرير_كاونتير` | `serde.se.Renderer.counter` | دالة |
| `سيرد_سي_رينديرير_كوستوم_فيلد_سيرياليزير` | `serde.se.Renderer.custom_field_serializer` | دالة |
| `سيرد_سي_رينديرير_ليتيرال` | `serde.se.Renderer.literal` | دالة |
| `سيرد_سي_رينديرير_نص` | `serde.se.Renderer.string` | دالة |
| `سيرد_سي_رينديرير_وبت` | `serde.se.Renderer.opt` | دالة |
| `سيرد_سي_رينديرير_ينوم` | `serde.se.Renderer.enum` | دالة |
| `سيرد_سي_سي_فيلد` | `serde.se.SeField` | دالة |
| `سيرد_سي_سيرد_ليجاسي_كوستوم_كلاس_سيرياليزير` | `serde.se.serde_legacy_custom_class_serializer` | دالة |
| `سيرد_سي_سيرياليز` | `serde.se.serialize` | دالة |
| `سيرد_سي_سيرياليزير` | `serde.se.Serializer` | دالة |
| `سيرد_سي_سيرياليزير_سيرياليز` | `serde.se.Serializer.serialize` | دالة |
| `سيرد_سي_سيفيلدس` | `serde.se.sefields` | دالة |
| `سيرد_سي_هل_داتاكلاس_ويثاوت_سي` | `serde.se.is_dataclass_without_se` | دالة |
| `سيرد_سي_هل_سيرياليزابل` | `serde.se.is_serializable` | دالة |
| `سيرد_سي_ينوم_قيمة` | `serde.se.enum_value` | دالة |
| `سيرد_سيرد` | `serde.serde` | دالة |
| `سيرد_كور_أضف_ديسيرياليزير` | `serde.core.add_deserializer` | دالة |
| `سيرد_كور_أضف_سيرياليزير` | `serde.core.add_serializer` | دالة |
| `سيرد_كور_أضف_فونك` | `serde.core.add_func` | دالة |
| `سيرد_كور_اتحاد_ذاكرة_مؤقتة_مفتاح` | `serde.core.UnionCacheKey` | دالة |
| `سيرد_كور_اتحاد_فونك_اسم` | `serde.core.union_func_name` | دالة |
| `سيرد_كور_ادجاسينت_تاجينج` | `serde.core.AdjacentTagging` | دالة |
| `سيرد_كور_تاجينج` | `serde.core.Tagging` | دالة |
| `سيرد_كور_تاجينج_برودوك_فريد_كلاس_اسم` | `serde.core.Tagging.produce_unique_class_name` | دالة |
| `سيرد_كور_تاجينج_تشيك` | `serde.core.Tagging.check` | دالة |
| `سيرد_كور_تاجينج_هل_ادجاسينت` | `serde.core.Tagging.is_adjacent` | دالة |
| `سيرد_كور_تاجينج_هل_تاجابل` | `serde.core.Tagging.is_taggable` | دالة |
| `سيرد_كور_تاجينج_هل_ونتاجيد` | `serde.core.Tagging.is_untagged` | دالة |
| `سيرد_كور_تاجينج_هل_يكستيرنال` | `serde.core.Tagging.is_external` | دالة |
| `سيرد_كور_تاجينج_هل_ينتيرنال` | `serde.core.Tagging.is_internal` | دالة |
| `سيرد_كور_جلب_ترانسبارينت_فيلد` | `serde.core.get_transparent_field` | دالة |
| `سيرد_كور_جين` | `serde.core.gen` | دالة |
| `سيرد_كور_ديسيرياليز_ينوم` | `serde.core.deserialize_enum` | دالة |
| `سيرد_كور_ذاكرة_مؤقتة` | `serde.core.Cache` | دالة |
| `سيرد_كور_ذاكرة_مؤقتة_ديسيرياليز` | `serde.core.Cache.deserialize` | دالة |
| `سيرد_كور_ذاكرة_مؤقتة_ديسيرياليز_اتحاد` | `serde.core.Cache.deserialize_union` | دالة |
| `سيرد_كور_ذاكرة_مؤقتة_سيرياليز` | `serde.core.Cache.serialize` | دالة |
| `سيرد_كور_ذاكرة_مؤقتة_سيرياليز_اتحاد` | `serde.core.Cache.serialize_union` | دالة |
| `سيرد_كور_ريس_ونسوبورتيد_نوع` | `serde.core.raise_unsupported_type` | دالة |
| `سيرد_كور_سطّح_وبتس` | `serde.core.FlattenOpts` | دالة |
| `سيرد_كور_سكوب` | `serde.core.Scope` | دالة |
| `سيرد_كور_سكيب_يف_افتراضي` | `serde.core.skip_if_default` | دالة |
| `سيرد_كور_سكيب_يف_خطأ` | `serde.core.skip_if_false` | دالة |
| `سيرد_كور_سكيب_يف_لاشيء` | `serde.core.skip_if_none` | دالة |
| `سيرد_كور_شاولد_يمبل_داتاكلاس` | `serde.core.should_impl_dataclass` | دالة |
| `سيرد_كور_فونك` | `serde.core.Func` | دالة |
| `سيرد_كور_فيلد` | `serde.core.Field` | دالة |
| `سيرد_كور_فيلد_2` | `serde.core.field` | دالة |
| `سيرد_كور_فيلد_إلى_داتاكلاس` | `serde.core.Field.to_dataclass` | دالة |
| `سيرد_كور_فيلد_سوبورتس_افتراضي` | `serde.core.Field.supports_default` | دالة |
| `سيرد_كور_فيلد_فروم_داتاكلاس` | `serde.core.Field.from_dataclass` | دالة |
| `سيرد_كور_فيلد_كونف_اسم` | `serde.core.Field.conv_name` | دالة |
| `سيرد_كور_فيلد_مانجل` | `serde.core.Field.mangle` | دالة |
| `سيرد_كور_فيلد_هل_سيلف_ريفيرينسينج` | `serde.core.Field.is_self_referencing` | دالة |
| `سيرد_كور_فيلدس` | `serde.core.fields` | دالة |
| `سيرد_كور_كلاس_ديسيرياليزير` | `serde.core.ClassDeserializer` | دالة |
| `سيرد_كور_كلاس_ديسيرياليزير_ديسيرياليز` | `serde.core.ClassDeserializer.deserialize` | دالة |
| `سيرد_كور_كلاس_سيرياليزير` | `serde.core.ClassSerializer` | دالة |
| `سيرد_كور_كلاس_سيرياليزير_سيرياليز` | `serde.core.ClassSerializer.serialize` | دالة |
| `سيرد_كور_كونف` | `serde.core.conv` | دالة |
| `سيرد_كور_كويرك_وبجيكت` | `serde.core.coerce_object` | دالة |
| `سيرد_كور_ليتيرال_فونك_اسم` | `serde.core.literal_func_name` | دالة |
| `سيرد_كور_نوع_تشيك` | `serde.core.TypeCheck` | دالة |
| `سيرد_كور_نوع_تشيك_هل_صارم` | `serde.core.TypeCheck.is_strict` | دالة |
| `سيرد_كور_نوع_تشيك_هل_كويرك` | `serde.core.TypeCheck.is_coerce` | دالة |
| `سيرد_كور_هل_اتحاد_ينستانك` | `serde.core.is_union_instance` | دالة |
| `سيرد_كور_هل_جينيريك_ينستانك` | `serde.core.is_generic_instance` | دالة |
| `سيرد_كور_هل_ديكوي_ينستانك` | `serde.core.is_deque_instance` | دالة |
| `سيرد_كور_هل_صف_ينستانك` | `serde.core.is_tuple_instance` | دالة |
| `سيرد_كور_هل_ضبط_ينستانك` | `serde.core.is_set_instance` | دالة |
| `سيرد_كور_هل_قائمة_ينستانك` | `serde.core.is_list_instance` | دالة |
| `سيرد_كور_هل_قاموس_ينستانك` | `serde.core.is_dict_instance` | دالة |
| `سيرد_كور_هل_كاونتير_ينستانك` | `serde.core.is_counter_instance` | دالة |
| `سيرد_كور_هل_وبت_ينستانك` | `serde.core.is_opt_instance` | دالة |
| `سيرد_كور_هل_ينستانك` | `serde.core.is_instance` | دالة |
| `سيرد_كور_يملك_افتراضي` | `serde.core.has_default` | دالة |
| `سيرد_كور_يملك_افتراضي_فاكتوري` | `serde.core.has_default_factory` | دالة |
| `سيرد_كور_ينتيرنال_تاجينج` | `serde.core.InternalTagging` | دالة |
| `سيرد_كور_ينسور` | `serde.core.ensure` | دالة |
| `سيرد_كور_ينيت` | `serde.core.init` | دالة |
| `سيرد_كومبات_اتحاد_ارجس` | `serde.compat.union_args` | دالة |
| `سيرد_كومبات_تكرار_أنواع` | `serde.compat.iter_types` | دالة |
| `سيرد_كومبات_تكرار_ليتيرالس` | `serde.compat.iter_literals` | دالة |
| `سيرد_كومبات_تكرار_ونيونس` | `serde.compat.iter_unions` | دالة |
| `سيرد_كومبات_جد_جينيريك_ارج` | `serde.compat.find_generic_arg` | دالة |
| `سيرد_كومبات_جلب_بيب_695_نوع_الياس_قيمة` | `serde.compat.get_pep695_type_alias_value` | دالة |
| `سيرد_كومبات_جلب_جينيريك_ارج` | `serde.compat.get_generic_arg` | دالة |
| `سيرد_كومبات_جلب_نب_ارجس` | `serde.compat.get_np_args` | دالة |
| `سيرد_كومبات_جلب_نب_وريجين` | `serde.compat.get_np_origin` | دالة |
| `سيرد_كومبات_داتاكلاس_فيلدس` | `serde.compat.dataclass_fields` | دالة |
| `سيرد_كومبات_ذاكرة_مؤقتة` | `serde.compat.cache` | دالة |
| `سيرد_كومبات_سترينجيفي_ليتيرال` | `serde.compat.stringify_literal` | دالة |
| `سيرد_كومبات_سيرد_خطأ` | `serde.compat.SerdeError` | دالة |
| `سيرد_كومبات_سيرد_سكيب` | `serde.compat.SerdeSkip` | دالة |
| `سيرد_كومبات_نوع_ارجس` | `serde.compat.type_args` | دالة |
| `سيرد_كومبات_هل_بيب_695_نوع_الياس` | `serde.compat.is_pep695_type_alias` | دالة |
| `سيرد_كومبات_هل_تاريخ_ووقت` | `serde.compat.is_datetime` | دالة |
| `سيرد_كومبات_هل_تاريخ_ووقت_ينستانك` | `serde.compat.is_datetime_instance` | دالة |
| `سيرد_كومبات_هل_سطّح_قاموس` | `serde.compat.is_flatten_dict` | دالة |
| `سيرد_كومبات_هل_نص_سيرياليزابل_ينستانك` | `serde.compat.is_str_serializable_instance` | دالة |
| `سيرد_كومبات_هل_هاشابل` | `serde.compat.is_hashable` | دالة |
| `سيرد_كومبات_هل_وبت` | `serde.compat.is_opt` | دالة |
| `سيرد_كومبات_هل_وبت_داتاكلاس` | `serde.compat.is_opt_dataclass` | دالة |
| `سيرد_كومبات_هل_يليبسيس` | `serde.compat.is_ellipsis` | دالة |
| `سيرد_كومبات_وسير_خطأ` | `serde.compat.UserError` | دالة |
| `سيرد_مسجباك_إلى_مسجباك` | `serde.msgpack.to_msgpack` | دالة |
| `سيرد_مسجباك_فروم_مسجباك` | `serde.msgpack.from_msgpack` | دالة |
| `سيرد_مسجباك_مسج_باك_ديسيرياليزير` | `serde.msgpack.MsgPackDeserializer` | دالة |
| `سيرد_مسجباك_مسج_باك_ديسيرياليزير_ديسيرياليز` | `serde.msgpack.MsgPackDeserializer.deserialize` | دالة |
| `سيرد_مسجباك_مسج_باك_سيرياليزير` | `serde.msgpack.MsgPackSerializer` | دالة |
| `سيرد_مسجباك_مسج_باك_سيرياليزير_سيرياليز` | `serde.msgpack.MsgPackSerializer.serialize` | دالة |
| `سيرد_نومبي_ديسيرياليز_نومبي_اري` | `serde.numpy.deserialize_numpy_array` | دالة |
| `سيرد_نومبي_ديسيرياليز_نومبي_اري_ديريكت` | `serde.numpy.deserialize_numpy_array_direct` | دالة |
| `سيرد_نومبي_ديسيرياليز_نومبي_جاكستيبينج_اري` | `serde.numpy.deserialize_numpy_jaxtyping_array` | دالة |
| `سيرد_نومبي_ديسيرياليز_نومبي_سكالار` | `serde.numpy.deserialize_numpy_scalar` | دالة |
| `سيرد_نومبي_سيرياليز_نومبي_اري` | `serde.numpy.serialize_numpy_array` | دالة |
| `سيرد_نومبي_سيرياليز_نومبي_تاريخ_ووقت` | `serde.numpy.serialize_numpy_datetime` | دالة |
| `سيرد_نومبي_سيرياليز_نومبي_سكالار` | `serde.numpy.serialize_numpy_scalar` | دالة |
| `سيرد_نومبي_فولنام` | `serde.numpy.fullname` | دالة |
| `سيرد_نومبي_هل_بار_نومبي_اري` | `serde.numpy.is_bare_numpy_array` | دالة |
| `سيرد_نومبي_هل_نومبي_اري` | `serde.numpy.is_numpy_array` | دالة |
| `سيرد_نومبي_هل_نومبي_افيلابل` | `serde.numpy.is_numpy_available` | دالة |
| `سيرد_نومبي_هل_نومبي_تاريخ_ووقت` | `serde.numpy.is_numpy_datetime` | دالة |
| `سيرد_نومبي_هل_نومبي_جاكستيبينج` | `serde.numpy.is_numpy_jaxtyping` | دالة |
| `سيرد_نومبي_هل_نومبي_سكالار` | `serde.numpy.is_numpy_scalar` | دالة |
| `سيرد_نومبي_هل_نومبي_نوع` | `serde.numpy.is_numpy_type` | دالة |
| `سيرد_نومبي_ينكود_نومبي` | `serde.numpy.encode_numpy` | دالة |
| `سيرد_يامل_إلى_يامل` | `serde.yaml.to_yaml` | دالة |
| `سيرد_يامل_ديسيرياليز_يامل_أرقام` | `serde.yaml.deserialize_yaml_numbers` | دالة |
| `سيرد_يامل_فروم_يامل` | `serde.yaml.from_yaml` | دالة |
| `سيرد_يامل_يامل_ديسيرياليزير` | `serde.yaml.YamlDeserializer` | دالة |
| `سيرد_يامل_يامل_ديسيرياليزير_ديسيرياليز` | `serde.yaml.YamlDeserializer.deserialize` | دالة |
| `سيرد_يامل_يامل_سيرياليزير` | `serde.yaml.YamlSerializer` | دالة |
| `سيرد_يامل_يامل_سيرياليزير_سيرياليز` | `serde.yaml.YamlSerializer.serialize` | دالة |
| `سيرد_ينسبيكت_مين` | `serde.inspect.main` | دالة |
| `سيرد_ينسبيكت_ينسبيكت` | `serde.inspect.inspect` | دالة |
| `سيرد_دي_FROM_DICT` | `serde.de.FROM_DICT` | ثابت |
| `سيرد_دي_FROM_ITER` | `serde.de.FROM_ITER` | ثابت |
| `سيرد_دي_SERDE_SCOPE` | `serde.de.SERDE_SCOPE` | ثابت |
| `سيرد_دي_UNION_DE_بريفيكس` | `serde.de.UNION_DE_PREFIX` | ثابت |
| `سيرد_سي_SERDE_SCOPE` | `serde.se.SERDE_SCOPE` | ثابت |
| `سيرد_سي_TO_DICT` | `serde.se.TO_DICT` | ثابت |
| `سيرد_سي_TO_ITER` | `serde.se.TO_ITER` | ثابت |
| `سيرد_سي_UNION_SE_بريفيكس` | `serde.se.UNION_SE_PREFIX` | ثابت |
| `سيرد_كور_FROM_DICT` | `serde.core.FROM_DICT` | ثابت |
| `سيرد_كور_FROM_ITER` | `serde.core.FROM_ITER` | ثابت |
| `سيرد_كور_SERDE_SCOPE` | `serde.core.SERDE_SCOPE` | ثابت |
| `سيرد_كور_TO_DICT` | `serde.core.TO_DICT` | ثابت |
| `سيرد_كور_TO_ITER` | `serde.core.TO_ITER` | ثابت |
| `سيرد_كور_TYPE_CHECK` | `serde.core.TYPE_CHECK` | ثابت |
| `سيرد_كور_UNION_DE_بريفيكس` | `serde.core.UNION_DE_PREFIX` | ثابت |
| `سيرد_كور_UNION_SE_بريفيكس` | `serde.core.UNION_SE_PREFIX` | ثابت |
| `سيرد_كور_ليتيرال_DE_بريفيكس` | `serde.core.LITERAL_DE_PREFIX` | ثابت |
| `سيرد_ينسبيكت_SERDE_SCOPE` | `serde.inspect.SERDE_SCOPE` | ثابت |
