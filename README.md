Last updated: 2026-12-05

# مكتبة flyshell للغة APL

مكتبة flyshell للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `flyshell`.

## التثبيت

```
عمار مكتبة تحميل flyshell
```

أو من داخل مشروعك:

```apl
استورد flyshell
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `flyshell`، فلازم تكون متسطبة:

```
pip install flyshell
```

## الكلمات اللي بتضيفها

**213 عنصراً عربياً** (الدوال: 208، الثوابت: 5).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `فليشيل_اكاونتس_اوث_سيتوب_اك` | `flyshell.accounts.auth.setup_acc` | دالة |
| `فليشيل_اكاونتس_اوث_فيريفي_باسورد` | `flyshell.accounts.auth.verify_password` | دالة |
| `فليشيل_اكاونتس_اوث_قفل` | `flyshell.accounts.auth.Lock` | دالة |
| `فليشيل_اكاونتس_اوث_قفل_يكسيكوت` | `flyshell.accounts.auth.Lock.execute` | دالة |
| `فليشيل_اكاونتس_اوث_لوجين_فلو` | `flyshell.accounts.auth.login_flow` | دالة |
| `فليشيل_اكاونتس_اوث_هاش_باسورد` | `flyshell.accounts.auth.hash_password` | دالة |
| `فليشيل_بكجم_لودير_بويلد_كونتيكست` | `flyshell.pkgm.loader.build_context` | دالة |
| `فليشيل_بكجم_لودير_سكان_بلوجينس` | `flyshell.pkgm.loader.scan_plugins` | دالة |
| `فليشيل_بكجم_لودير_ونلود_بلوجينس` | `flyshell.pkgm.loader.unload_plugins` | دالة |
| `فليشيل_بكجم_مفاتيح_احذف_بلوجين_ابي_مفتاح` | `flyshell.pkgm.keys.remove_plugin_api_key` | دالة |
| `فليشيل_بكجم_مفاتيح_تشيك_بلوجين_ابي_مفاتيح` | `flyshell.pkgm.keys.check_plugin_api_keys` | دالة |
| `فليشيل_بكجم_مفاتيح_جلب_بلوجين_ابي_مفاتيح` | `flyshell.pkgm.keys.get_plugin_api_keys` | دالة |
| `فليشيل_بكجم_مفاتيح_جلب_بلوجين_مفاتيح_فورماتيد` | `flyshell.pkgm.keys.get_plugin_keys_formatted` | دالة |
| `فليشيل_بكجم_مفاتيح_جلب_كل_مفاتيح` | `flyshell.pkgm.keys.get_all_keys` | دالة |
| `فليشيل_بكجم_مفاتيح_ضبط_بلوجين_ابي_مفتاح` | `flyshell.pkgm.keys.set_plugin_api_key` | دالة |
| `فليشيل_بكجم_ينسبيكتيون_تشيك_كل_بلوجين_ديبيندينسيس` | `flyshell.pkgm.inspection.check_all_plugin_dependencies` | دالة |
| `فليشيل_بكجم_ينسبيكتيون_تشيك_مودول_ينستاليد` | `flyshell.pkgm.inspection.check_module_installed` | دالة |
| `فليشيل_بكجم_ينسبيكتيون_فيريفي_بلوجين_ديبيندينسيس` | `flyshell.pkgm.inspection.verify_plugin_dependencies` | دالة |
| `فليشيل_بويلتين_بكج_بكج` | `flyshell.builtin.pkg.Pkg` | دالة |
| `فليشيل_بويلتين_بكج_بكج_ابي` | `flyshell.builtin.pkg.PkgApi` | دالة |
| `فليشيل_بويلتين_بكج_بكج_ابي_يكسيكوت` | `flyshell.builtin.pkg.PkgApi.execute` | دالة |
| `فليشيل_بويلتين_بكج_بكج_بلوجينس` | `flyshell.builtin.pkg.PkgPlugins` | دالة |
| `فليشيل_بويلتين_بكج_بكج_بلوجينس_يكسيكوت` | `flyshell.builtin.pkg.PkgPlugins.execute` | دالة |
| `فليشيل_بويلتين_بكج_بكج_جلب_سوبكوماندس` | `flyshell.builtin.pkg.Pkg.get_subcommands` | دالة |
| `فليشيل_بويلتين_دب_دب` | `flyshell.builtin.db.Db` | دالة |
| `فليشيل_بويلتين_دب_دب_امسح` | `flyshell.builtin.db.DbClear` | دالة |
| `فليشيل_بويلتين_دب_دب_امسح_يكسيكوت` | `flyshell.builtin.db.DbClear.execute` | دالة |
| `فليشيل_بويلتين_دب_دب_جلب_سوبكوماندس` | `flyshell.builtin.db.Db.get_subcommands` | دالة |
| `فليشيل_بويلتين_دب_دب_ديل` | `flyshell.builtin.db.DbDel` | دالة |
| `فليشيل_بويلتين_دب_دب_ديل_يكسيكوت` | `flyshell.builtin.db.DbDel.execute` | دالة |
| `فليشيل_بويلتين_دب_دب_فرّغ` | `flyshell.builtin.db.DbDump` | دالة |
| `فليشيل_بويلتين_دب_دب_فرّغ_يكسيكوت` | `flyshell.builtin.db.DbDump.execute` | دالة |
| `فليشيل_بويلتين_سيستيم_افتح_ملف` | `flyshell.builtin.system.OpenFile` | دالة |
| `فليشيل_بويلتين_سيستيم_افتح_ملف_يكسيكوت` | `flyshell.builtin.system.OpenFile.execute` | دالة |
| `فليشيل_بويلتين_سيستيم_سيس_يكس` | `flyshell.builtin.system.SysExe` | دالة |
| `فليشيل_بويلتين_سيستيم_سيس_يكس_يكسيكوت` | `flyshell.builtin.system.SysExe.execute` | دالة |
| `فليشيل_بويلتين_سيستيم_كد` | `flyshell.builtin.system.Cd` | دالة |
| `فليشيل_بويلتين_سيستيم_كد_يكسيكوت` | `flyshell.builtin.system.Cd.execute` | دالة |
| `فليشيل_بويلتين_فس_فس` | `flyshell.builtin.fs.Fs` | دالة |
| `فليشيل_بويلتين_فس_فس_جلب_سوبكوماندس` | `flyshell.builtin.fs.Fs.get_subcommands` | دالة |
| `فليشيل_بويلتين_فس_فس_ستاتوس` | `flyshell.builtin.fs.FsStatus` | دالة |
| `فليشيل_بويلتين_فس_فس_ستاتوس_يكسيكوت` | `flyshell.builtin.fs.FsStatus.execute` | دالة |
| `فليشيل_بويلتين_فس_فس_سيسون` | `flyshell.builtin.fs.FsSeason` | دالة |
| `فليشيل_بويلتين_فس_فس_سيسون_يكسيكوت` | `flyshell.builtin.fs.FsSeason.execute` | دالة |
| `فليشيل_بويلتين_فس_فس_فيرسيون` | `flyshell.builtin.fs.FsVersion` | دالة |
| `فليشيل_بويلتين_فس_فس_فيرسيون_يكسيكوت` | `flyshell.builtin.fs.FsVersion.execute` | دالة |
| `فليشيل_بويلتين_فس_فس_ليسينك` | `flyshell.builtin.fs.FsLicence` | دالة |
| `فليشيل_بويلتين_فس_فس_ليسينك_يكسيكوت` | `flyshell.builtin.fs.FsLicence.execute` | دالة |
| `فليشيل_بويلتين_فس_فس_معلومات` | `flyshell.builtin.fs.FsInfo` | دالة |
| `فليشيل_بويلتين_فس_فس_معلومات_يكسيكوت` | `flyshell.builtin.fs.FsInfo.execute` | دالة |
| `فليشيل_بويلتين_ليفيسيكل_ريبوت` | `flyshell.builtin.lifecycle.Reboot` | دالة |
| `فليشيل_بويلتين_ليفيسيكل_ريبوت_يكسيكوت` | `flyshell.builtin.lifecycle.Reboot.execute` | دالة |
| `فليشيل_بويلتين_ليفيسيكل_كيل` | `flyshell.builtin.lifecycle.Kill` | دالة |
| `فليشيل_بويلتين_ليفيسيكل_كيل_يكسيكوت` | `flyshell.builtin.lifecycle.Kill.execute` | دالة |
| `فليشيل_بويلتين_ليفيسيكل_نوم` | `flyshell.builtin.lifecycle.Sleep` | دالة |
| `فليشيل_بويلتين_ليفيسيكل_نوم_يكسيكوت` | `flyshell.builtin.lifecycle.Sleep.execute` | دالة |
| `فليشيل_بويلتين_وتيلس_امسح` | `flyshell.builtin.utils.Clear` | دالة |
| `فليشيل_بويلتين_وتيلس_امسح_يكسيكوت` | `flyshell.builtin.utils.Clear.execute` | دالة |
| `فليشيل_بويلتين_وتيلس_هيستوري` | `flyshell.builtin.utils.History` | دالة |
| `فليشيل_بويلتين_وتيلس_هيستوري_يكسيكوت` | `flyshell.builtin.utils.History.execute` | دالة |
| `فليشيل_بويلتين_وتيلس_يتشو` | `flyshell.builtin.utils.Echo` | دالة |
| `فليشيل_بويلتين_وتيلس_يتشو_يكسيكوت` | `flyshell.builtin.utils.Echo.execute` | دالة |
| `فليشيل_بيانات_إعداد_احذف_إعداد` | `flyshell.data.config.delete_config` | دالة |
| `فليشيل_بيانات_إعداد_جلب_إعداد` | `flyshell.data.config.get_config` | دالة |
| `فليشيل_بيانات_إعداد_ضبط_إعداد` | `flyshell.data.config.set_config` | دالة |
| `فليشيل_بيانات_اوث_امسح_اوث` | `flyshell.data.auth.clear_auth` | دالة |
| `فليشيل_بيانات_اوث_جلب_اوث` | `flyshell.data.auth.get_auth` | دالة |
| `فليشيل_بيانات_اوث_ضبط_اوث` | `flyshell.data.auth.set_auth` | دالة |
| `فليشيل_بيانات_بلوجينس_احذف_بلوجين_بيانات` | `flyshell.data.plugins.delete_plugin_data` | دالة |
| `فليشيل_بيانات_بلوجينس_بورج_بلوجين` | `flyshell.data.plugins.purge_plugin` | دالة |
| `فليشيل_بيانات_بلوجينس_بورج_كل_بلوجين_بيانات` | `flyshell.data.plugins.purge_all_plugin_data` | دالة |
| `فليشيل_بيانات_بلوجينس_جلب_بلوجين_بيانات` | `flyshell.data.plugins.get_plugin_data` | دالة |
| `فليشيل_بيانات_بلوجينس_جلب_كل_بلوجين_بيانات` | `flyshell.data.plugins.get_all_plugin_data` | دالة |
| `فليشيل_بيانات_بلوجينس_ريجيستير_بلوجين` | `flyshell.data.plugins.register_plugin` | دالة |
| `فليشيل_بيانات_بلوجينس_ضبط_بلوجين_بيانات` | `flyshell.data.plugins.set_plugin_data` | دالة |
| `فليشيل_بيانات_دب_ماناجير_امسح_ذاكرة_مؤقتة` | `flyshell.data.db_manager.clear_cache` | دالة |
| `فليشيل_بيانات_دب_ماناجير_امسح_كل_كاتشيس` | `flyshell.data.db_manager.clear_all_caches` | دالة |
| `فليشيل_بيانات_دب_ماناجير_جلب_بوفير` | `flyshell.data.db_manager.get_buffer` | دالة |
| `فليشيل_بيانات_دب_ماناجير_جلب_ذاكرة_مؤقتة_سوماري` | `flyshell.data.db_manager.get_cache_summary` | دالة |
| `فليشيل_بيانات_دب_ماناجير_جلب_ستوراج_حجم` | `flyshell.data.db_manager.get_storage_size` | دالة |
| `فليشيل_بيانات_دب_ماناجير_جلب_كونيكتيون` | `flyshell.data.db_manager.get_connection` | دالة |
| `فليشيل_بيانات_دب_ماناجير_فرّغ_ذاكرة_مؤقتة` | `flyshell.data.db_manager.dump_cache` | دالة |
| `فليشيل_بيانات_دب_ماناجير_فرّغ_كل_كاتشيس` | `flyshell.data.db_manager.dump_all_caches` | دالة |
| `فليشيل_بيانات_دب_ماناجير_ينيتياليس` | `flyshell.data.db_manager.initialise` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير` | `flyshell.data.cache.StorageBuffer` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_ألحق_هيستوري` | `flyshell.data.cache.StorageBuffer.append_history` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_احذف_إعداد` | `flyshell.data.cache.StorageBuffer.delete_config` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_احذف_بلوجين_بيانات` | `flyshell.data.cache.StorageBuffer.delete_plugin_data` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_امسح` | `flyshell.data.cache.StorageBuffer.clear` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_امسح_اوث` | `flyshell.data.cache.StorageBuffer.clear_auth` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_امسح_هيستوري` | `flyshell.data.cache.StorageBuffer.clear_history` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_بورج_بلوجين` | `flyshell.data.cache.StorageBuffer.purge_plugin` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_بورج_كل_بلوجين_بيانات` | `flyshell.data.cache.StorageBuffer.purge_all_plugin_data` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_بيندينج_سوماري` | `flyshell.data.cache.StorageBuffer.pending_summary` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_ريجيستير_بلوجين` | `flyshell.data.cache.StorageBuffer.register_plugin` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_ريسولف_إعداد` | `flyshell.data.cache.StorageBuffer.resolve_config` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_ريسولف_اوث` | `flyshell.data.cache.StorageBuffer.resolve_auth` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_ريسولف_بلوجين_بيانات` | `flyshell.data.cache.StorageBuffer.resolve_plugin_data` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_ريسيت_حالة` | `flyshell.data.cache.StorageBuffer.reset_state` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_ضبط_إعداد` | `flyshell.data.cache.StorageBuffer.set_config` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_ضبط_اوث` | `flyshell.data.cache.StorageBuffer.set_auth` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_ضبط_بلوجين_بيانات` | `flyshell.data.cache.StorageBuffer.set_plugin_data` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_فرّغ` | `flyshell.data.cache.StorageBuffer.dump` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_ميرج_كل_بلوجين_بيانات` | `flyshell.data.cache.StorageBuffer.merge_all_plugin_data` | دالة |
| `فليشيل_بيانات_ذاكرة_مؤقتة_ستوراج_بوفير_ميرج_هيستوري` | `flyshell.data.cache.StorageBuffer.merge_history` | دالة |
| `فليشيل_بيانات_هيستوري_ألحق_هيستوري` | `flyshell.data.history.append_history` | دالة |
| `فليشيل_بيانات_هيستوري_امسح_هيستوري` | `flyshell.data.history.clear_history` | دالة |
| `فليشيل_بيانات_هيستوري_جلب_هيستوري` | `flyshell.data.history.get_history` | دالة |
| `فليشيل_بيانات_ينف_إنشاء_ينف` | `flyshell.data.env.create_env` | دالة |
| `فليشيل_بيانات_ينف_احذف_ينف_ينتري` | `flyshell.data.env.delete_env_entry` | دالة |
| `فليشيل_بيانات_ينف_اقرأ_ينف_ملف` | `flyshell.data.env.read_env_file` | دالة |
| `فليشيل_بيانات_ينف_جلب_ينف_مسار` | `flyshell.data.env.get_env_path` | دالة |
| `فليشيل_بيانات_ينف_ضبط_ينف_ينتري` | `flyshell.data.env.set_env_entry` | دالة |
| `فليشيل_تشيك_ناتيف` | `flyshell.check_native` | دالة |
| `فليشيل_ديسكريبتورس_اوتبوت_اوتبوت_تدفق` | `flyshell.descriptors.output.OutputStream` | دالة |
| `فليشيل_ديسكريبتورس_اوتبوت_اوتبوت_تدفق_أغلق` | `flyshell.descriptors.output.OutputStream.close` | دالة |
| `فليشيل_ديسكريبتورس_اوتبوت_اوتبوت_تدفق_اكتب` | `flyshell.descriptors.output.OutputStream.write` | دالة |
| `فليشيل_ديسكريبتورس_اوتبوت_اوتبوت_تدفق_بيند` | `flyshell.descriptors.output.OutputStream.bind` | دالة |
| `فليشيل_ديسكريبتورس_اوتبوت_اوتبوت_تدفق_ضبط_راوتينج` | `flyshell.descriptors.output.OutputStream.set_routing` | دالة |
| `فليشيل_ديسكريبتورس_اوتبوت_اوتبوت_تدفق_فلوش` | `flyshell.descriptors.output.OutputStream.flush` | دالة |
| `فليشيل_ديسكريبتورس_اوتبوت_اوتبوت_تدفق_وريتيلينيس` | `flyshell.descriptors.output.OutputStream.writelines` | دالة |
| `فليشيل_ديسكريبتورس_اوتبوت_اوتبوت_تدفق_يساتي` | `flyshell.descriptors.output.OutputStream.isatty` | دالة |
| `فليشيل_ستارتوب_بوت_شوتدون` | `flyshell.startup.boot.shutdown` | دالة |
| `فليشيل_ستارتوب_بوت_لاونتش` | `flyshell.startup.boot.launch` | دالة |
| `فليشيل_ستارتوب_تشيكس_تشيك_ريجيستري` | `flyshell.startup.checks.check_registry` | دالة |
| `فليشيل_ستارتوب_تشيكس_تشيك_ستوراج` | `flyshell.startup.checks.check_storage` | دالة |
| `فليشيل_ستارتوب_تشيكس_تشيك_مودوليس` | `flyshell.startup.checks.check_modules` | دالة |
| `فليشيل_ستارتوب_تشيكس_تشيك_ميتاداتا` | `flyshell.startup.checks.check_metadata` | دالة |
| `فليشيل_ستارتوب_تشيكس_تشيك_وبتيونال_فيتوريس` | `flyshell.startup.checks.check_optional_features` | دالة |
| `فليشيل_ستارتوب_تشيكس_تشيك_ينفيرونمينت` | `flyshell.startup.checks.check_environment` | دالة |
| `فليشيل_ستارتوب_تشيكس_شغّل_بريفليغت` | `flyshell.startup.checks.run_preflight` | دالة |
| `فليشيل_كور_بارسير_بارس_كوماندس` | `flyshell.core.parser.parse_commands` | دالة |
| `فليشيل_كور_ديسباتشير_سجل` | `flyshell.core.dispatcher.log` | دالة |
| `فليشيل_كور_ديسباتشير_يكسيكوت_سطر` | `flyshell.core.dispatcher.execute_line` | دالة |
| `فليشيل_كور_ديسباتشير_يكسيكوت_سينجل` | `flyshell.core.dispatcher.execute_single` | دالة |
| `فليشيل_كور_ريجيستري_بويلد_كوماند_ريجيستري` | `flyshell.core.registry.build_command_registry` | دالة |
| `فليشيل_كور_ريجيستري_كمدس` | `flyshell.core.registry.Cmds` | دالة |
| `فليشيل_كور_ريجيستري_كمدس_يكسيكوت` | `flyshell.core.registry.Cmds.execute` | دالة |
| `فليشيل_كور_كونسول_بوت` | `flyshell.core.console.boot` | دالة |
| `فليشيل_كور_كونسول_تشيك_ريدلين` | `flyshell.core.console.check_readline` | دالة |
| `فليشيل_كور_كونسول_جلب_وارنينجس` | `flyshell.core.console.get_warnings` | دالة |
| `فليشيل_كور_كونسول_حمّل_هيستوري` | `flyshell.core.console.load_history` | دالة |
| `فليشيل_كونتيكست_جلب_كتكس` | `flyshell.context.get_ctx` | دالة |
| `فليشيل_كونتيكست_ريسيت_كتكس` | `flyshell.context.reset_ctx` | دالة |
| `فليشيل_كونتيكست_ضبط_كتكس` | `flyshell.context.set_ctx` | دالة |
| `فليشيل_كونتيكست_فلي_كتكس` | `flyshell.context.FlyCtx` | دالة |
| `فليشيل_كونتيكست_فلي_كتكس_بروتيكتيد_ديرس` | `flyshell.context.FlyCtx.protected_dirs` | دالة |
| `فليشيل_كونتيكست_فلي_كتكس_جلب_فد` | `flyshell.context.FlyCtx.get_fd` | دالة |
| `فليشيل_كونتيكست_فلي_كتكس_ريسيت` | `flyshell.context.FlyCtx.reset` | دالة |
| `فليشيل_كونتيكست_فلي_كتكس_وبتيم` | `flyshell.context.FlyCtx.uptime` | دالة |
| `فليشيل_مجرد_أساس_بلوجين_أساس_بلوجين` | `flyshell.abstract.base_plugin.BasePlugin` | دالة |
| `فليشيل_مجرد_أساس_بلوجين_أساس_بلوجين_احذف_بيانات` | `flyshell.abstract.base_plugin.BasePlugin.delete_data` | دالة |
| `فليشيل_مجرد_أساس_بلوجين_أساس_بلوجين_جلب_ابي_مفتاح` | `flyshell.abstract.base_plugin.BasePlugin.get_api_key` | دالة |
| `فليشيل_مجرد_أساس_بلوجين_أساس_بلوجين_جلب_بيانات` | `flyshell.abstract.base_plugin.BasePlugin.get_data` | دالة |
| `فليشيل_مجرد_أساس_بلوجين_أساس_بلوجين_حمّل_ستوراج` | `flyshell.abstract.base_plugin.BasePlugin.load_storage` | دالة |
| `فليشيل_مجرد_أساس_بلوجين_أساس_بلوجين_ساف_ستوراج` | `flyshell.abstract.base_plugin.BasePlugin.save_storage` | دالة |
| `فليشيل_مجرد_أساس_بلوجين_أساس_بلوجين_شو_دوكس` | `flyshell.abstract.base_plugin.BasePlugin.show_docs` | دالة |
| `فليشيل_مجرد_أساس_بلوجين_أساس_بلوجين_ضبط_بيانات` | `flyshell.abstract.base_plugin.BasePlugin.set_data` | دالة |
| `فليشيل_مجرد_أساس_بلوجين_أساس_بلوجين_عند_حمّل` | `flyshell.abstract.base_plugin.BasePlugin.on_load` | دالة |
| `فليشيل_مجرد_أساس_بلوجين_أساس_بلوجين_عند_ونلود` | `flyshell.abstract.base_plugin.BasePlugin.on_unload` | دالة |
| `فليشيل_مجرد_أساس_بلوجين_أساس_بلوجين_هيلب` | `flyshell.abstract.base_plugin.BasePlugin.help` | دالة |
| `فليشيل_مجرد_أساس_بلوجين_أساس_بلوجين_يكسيكوت` | `flyshell.abstract.base_plugin.BasePlugin.execute` | دالة |
| `فليشيل_مجرد_أساس_ديسكريبتور_أساس_ديسكريبتور` | `flyshell.abstract.base_descriptor.BaseDescriptor` | دالة |
| `فليشيل_مجرد_أساس_ديسكريبتور_أساس_ديسكريبتور_أغلق` | `flyshell.abstract.base_descriptor.BaseDescriptor.close` | دالة |
| `فليشيل_مجرد_أساس_ديسكريبتور_أساس_ديسكريبتور_يساتي` | `flyshell.abstract.base_descriptor.BaseDescriptor.isatty` | دالة |
| `فليشيل_مجرد_أساس_كمد_أساس_كمد` | `flyshell.abstract.base_cmd.BaseCmd` | دالة |
| `فليشيل_مجرد_أساس_كمد_أساس_كمد_ريندير_فرام` | `flyshell.abstract.base_cmd.BaseCmd.render_frame` | دالة |
| `فليشيل_مجرد_أساس_كمد_أساس_كمد_فوتير` | `flyshell.abstract.base_cmd.BaseCmd.footer` | دالة |
| `فليشيل_مجرد_أساس_كمد_أساس_كمد_هيدير` | `flyshell.abstract.base_cmd.BaseCmd.header` | دالة |
| `فليشيل_مجرد_أساس_كمد_أساس_كمد_هيلب` | `flyshell.abstract.base_cmd.BaseCmd.help` | دالة |
| `فليشيل_مجرد_أساس_كمد_أساس_كمد_يكسيكوت` | `flyshell.abstract.base_cmd.BaseCmd.execute` | دالة |
| `فليشيل_مجرد_بارينت_كمد_بارينت_كمد` | `flyshell.abstract.parent_cmd.ParentCmd` | دالة |
| `فليشيل_مجرد_بارينت_كمد_بارينت_كمد_جلب_سوبكوماندس` | `flyshell.abstract.parent_cmd.ParentCmd.get_subcommands` | دالة |
| `فليشيل_مجرد_بارينت_كمد_بارينت_كمد_هيلب` | `flyshell.abstract.parent_cmd.ParentCmd.help` | دالة |
| `فليشيل_مجرد_بارينت_كمد_بارينت_كمد_يكسيكوت` | `flyshell.abstract.parent_cmd.ParentCmd.execute` | دالة |
| `فليشيل_ميسك_سيسونال_جلب_سيسون` | `flyshell.misc.seasonal.get_season` | دالة |
| `فليشيل_مين_مين` | `flyshell.main.main` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اقرأ_تاوتش` | `flyshell.native.diskops_read.Touch` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اقرأ_تاوتش_يكسيكوت` | `flyshell.native.diskops_read.Touch.execute` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اقرأ_دير` | `flyshell.native.diskops_read.Dir` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اقرأ_دير_يكسيكوت` | `flyshell.native.diskops_read.Dir.execute` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اقرأ_كات` | `flyshell.native.diskops_read.Cat` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اقرأ_كات_يكسيكوت` | `flyshell.native.diskops_read.Cat.execute` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اقرأ_مك_دير` | `flyshell.native.diskops_read.MkDir` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اقرأ_مك_دير_يكسيكوت` | `flyshell.native.diskops_read.MkDir.execute` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اكتب_انسخ` | `flyshell.native.diskops_write.Copy` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اكتب_انسخ_يكسيكوت` | `flyshell.native.diskops_write.Copy.execute` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اكتب_رم` | `flyshell.native.diskops_write.Rm` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اكتب_رم_دير` | `flyshell.native.diskops_write.RmDir` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اكتب_رم_دير_يكسيكوت` | `flyshell.native.diskops_write.RmDir.execute` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اكتب_رم_يكسيكوت` | `flyshell.native.diskops_write.Rm.execute` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اكتب_رينام` | `flyshell.native.diskops_write.Rename` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اكتب_رينام_يكسيكوت` | `flyshell.native.diskops_write.Rename.execute` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اكتب_موف` | `flyshell.native.diskops_write.Move` | دالة |
| `فليشيل_ناتيف_ديسكوبس_اكتب_موف_يكسيكوت` | `flyshell.native.diskops_write.Move.execute` | دالة |
| `فليشيل_ناتيف_ديسكوبس_بريدج_ترانسلات_خطأ` | `flyshell.native.diskops_bridge.translate_error` | دالة |
| `فليشيل_ناتيف_ديسكوبس_بريدج_يملك_ناتيف_سوبورت` | `flyshell.native.diskops_bridge.has_native_support` | دالة |
| `فليشيل_ناتيف_ديسكوبس_جوارد_فاليدات_احذف_تارجيت` | `flyshell.native.diskops_guard.validate_delete_target` | دالة |
| `فليشيل_ناتيف_ديسكوبس_جوارد_فاليدات_فليشيل_تارجيت` | `flyshell.native.diskops_guard.validate_flyshell_target` | دالة |
| `فليشيل_ناتيف_ليجاسي_ديسكوبس_لجك_تاوتش` | `flyshell.native.legacy.diskops.lgc_touch` | دالة |
| `فليشيل_ناتيف_ليجاسي_ديسكوبس_لجك_دير` | `flyshell.native.legacy.diskops.lgc_dir` | دالة |
| `فليشيل_ناتيف_ليجاسي_ديسكوبس_لجك_رم` | `flyshell.native.legacy.diskops.lgc_rm` | دالة |
| `فليشيل_ناتيف_ليجاسي_ديسكوبس_لجك_رمدير` | `flyshell.native.legacy.diskops.lgc_rmdir` | دالة |
| `فليشيل_ناتيف_ليجاسي_ديسكوبس_لجك_رينام` | `flyshell.native.legacy.diskops.lgc_rename` | دالة |
| `فليشيل_ناتيف_ليجاسي_ديسكوبس_لجك_كات` | `flyshell.native.legacy.diskops.lgc_cat` | دالة |
| `فليشيل_ناتيف_ليجاسي_ديسكوبس_لجك_كب` | `flyshell.native.legacy.diskops.lgc_cp` | دالة |
| `فليشيل_ناتيف_ليجاسي_ديسكوبس_لجك_مف` | `flyshell.native.legacy.diskops.lgc_mv` | دالة |
| `فليشيل_ناتيف_ليجاسي_ديسكوبس_لجك_مكدير` | `flyshell.native.legacy.diskops.lgc_mkdir` | دالة |
| `فليشيل_كونتيكست_TYPE_تشيكينج` | `flyshell.context.TYPE_CHECKING` | ثابت |
| `فليشيل_كونستانتس_BUILD` | `flyshell.constants.BUILD` | ثابت |
| `فليشيل_كونستانتس_CLEAR_سكرين` | `flyshell.constants.CLEAR_SCREEN` | ثابت |
| `فليشيل_كونستانتس_فيرسيون` | `flyshell.constants.VERSION` | ثابت |
| `فليشيل_كونستانتس_فيرفول` | `flyshell.constants.VERFULL` | ثابت |
