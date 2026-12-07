# مكتبة aws_encryption_sdk للغة APL

مكتبة aws_encryption_sdk للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `aws_encryption_sdk`.

## التثبيت

```
عمار مكتبة تحميل aws_encryption_sdk
```

أو من داخل مشروعك:

```apl
استورد aws_encryption_sdk
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `aws_encryption_sdk`، فلازم تكون متسطبة:

```
pip install aws-encryption-sdk
```

## الكلمات اللي بتضيفها

**258 عنصراً عربياً** (الدوال: 232، الثوابت: 26).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `اوس_ينكريبتيون_سدك_ستروكتوريس_بيانات_مفتاح` | `aws_encryption_sdk.structures.DataKey` | دالة |
| `اوس_ينكريبتيون_سدك_ستروكتوريس_راو_بيانات_مفتاح` | `aws_encryption_sdk.structures.RawDataKey` | دالة |
| `اوس_ينكريبتيون_سدك_ستروكتوريس_ماستير_مفتاح_معلومات` | `aws_encryption_sdk.structures.MasterKeyInfo` | دالة |
| `اوس_ينكريبتيون_سدك_ستروكتوريس_ميساج_هيدير` | `aws_encryption_sdk.structures.MessageHeader` | دالة |
| `اوس_ينكريبتيون_سدك_ستروكتوريس_ينكريبتيد_بيانات_مفتاح` | `aws_encryption_sdk.structures.EncryptedDataKey` | دالة |
| `اوس_ينكريبتيون_سدك_ستريمينج_كلينت_تدفق_ديكريبتور` | `aws_encryption_sdk.streaming_client.StreamDecryptor` | دالة |
| `اوس_ينكريبتيون_سدك_ستريمينج_كلينت_تدفق_ديكريبتور_أغلق` | `aws_encryption_sdk.streaming_client.StreamDecryptor.close` | دالة |
| `اوس_ينكريبتيون_سدك_ستريمينج_كلينت_تدفق_ينكريبتور` | `aws_encryption_sdk.streaming_client.StreamEncryptor` | دالة |
| `اوس_ينكريبتيون_سدك_ستريمينج_كلينت_تدفق_ينكريبتور_أغلق` | `aws_encryption_sdk.streaming_client.StreamEncryptor.close` | دالة |
| `اوس_ينكريبتيون_سدك_ستريمينج_كلينت_تدفق_ينكريبتور_جينيرات_هيدير` | `aws_encryption_sdk.streaming_client.StreamEncryptor.generate_header` | دالة |
| `اوس_ينكريبتيون_سدك_ستريمينج_كلينت_تدفق_ينكريبتور_سيفيرتيكست_طول` | `aws_encryption_sdk.streaming_client.StreamEncryptor.ciphertext_length` | دالة |
| `اوس_ينكريبتيون_سدك_ستريمينج_كلينت_ديكريبتور_إعداد` | `aws_encryption_sdk.streaming_client.DecryptorConfig` | دالة |
| `اوس_ينكريبتيون_سدك_ستريمينج_كلينت_ينكريبتور_إعداد` | `aws_encryption_sdk.streaming_client.EncryptorConfig` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_أساس_كريبتو_ماتيريالس_ذاكرة_مؤقتة` | `aws_encryption_sdk.caches.base.CryptoMaterialsCache` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_أساس_كريبتو_ماتيريالس_ذاكرة_مؤقتة_بوت_ديكريبتيون_ماتيريالس` | `aws_encryption_sdk.caches.base.CryptoMaterialsCache.put_decryption_materials` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_أساس_كريبتو_ماتيريالس_ذاكرة_مؤقتة_بوت_ينكريبتيون_ماتيريالس` | `aws_encryption_sdk.caches.base.CryptoMaterialsCache.put_encryption_materials` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_أساس_كريبتو_ماتيريالس_ذاكرة_مؤقتة_جلب_ديكريبتيون_ماتيريالس` | `aws_encryption_sdk.caches.base.CryptoMaterialsCache.get_decryption_materials` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_أساس_كريبتو_ماتيريالس_ذاكرة_مؤقتة_جلب_ينكريبتيون_ماتيريالس` | `aws_encryption_sdk.caches.base.CryptoMaterialsCache.get_encryption_materials` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_بويلد_ديكريبتيون_ماتيريالس_ذاكرة_مؤقتة_مفتاح` | `aws_encryption_sdk.caches.build_decryption_materials_cache_key` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_بويلد_ينكريبتيون_ماتيريالس_ذاكرة_مؤقتة_مفتاح` | `aws_encryption_sdk.caches.build_encryption_materials_cache_key` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_كريبتو_ماتيريالس_ذاكرة_مؤقتة_ينتري` | `aws_encryption_sdk.caches.CryptoMaterialsCacheEntry` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_كريبتو_ماتيريالس_ذاكرة_مؤقتة_ينتري_هل_تو_ولد` | `aws_encryption_sdk.caches.CryptoMaterialsCacheEntry.is_too_old` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_كريبتو_ماتيريالس_ذاكرة_مؤقتة_ينتري_هينتس` | `aws_encryption_sdk.caches.CryptoMaterialsCacheEntryHints` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_كريبتو_ماتيريالس_ذاكرة_مؤقتة_ينتري_ينفاليدات` | `aws_encryption_sdk.caches.CryptoMaterialsCacheEntry.invalidate` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_لوكال_لوكال_كريبتو_ماتيريالس_ذاكرة_مؤقتة` | `aws_encryption_sdk.caches.local.LocalCryptoMaterialsCache` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_لوكال_لوكال_كريبتو_ماتيريالس_ذاكرة_مؤقتة_احذف` | `aws_encryption_sdk.caches.local.LocalCryptoMaterialsCache.remove` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_لوكال_لوكال_كريبتو_ماتيريالس_ذاكرة_مؤقتة_امسح` | `aws_encryption_sdk.caches.local.LocalCryptoMaterialsCache.clear` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_لوكال_لوكال_كريبتو_ماتيريالس_ذاكرة_مؤقتة_بوت_ديكريبتيون_ماتيريالس` | `aws_encryption_sdk.caches.local.LocalCryptoMaterialsCache.put_decryption_materials` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_لوكال_لوكال_كريبتو_ماتيريالس_ذاكرة_مؤقتة_بوت_ينكريبتيون_ماتيريالس` | `aws_encryption_sdk.caches.local.LocalCryptoMaterialsCache.put_encryption_materials` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_لوكال_لوكال_كريبتو_ماتيريالس_ذاكرة_مؤقتة_جلب_ديكريبتيون_ماتيريالس` | `aws_encryption_sdk.caches.local.LocalCryptoMaterialsCache.get_decryption_materials` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_لوكال_لوكال_كريبتو_ماتيريالس_ذاكرة_مؤقتة_جلب_ينكريبتيون_ماتيريالس` | `aws_encryption_sdk.caches.local.LocalCryptoMaterialsCache.get_encryption_materials` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_نول_نول_كريبتو_ماتيريالس_ذاكرة_مؤقتة` | `aws_encryption_sdk.caches.null.NullCryptoMaterialsCache` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_نول_نول_كريبتو_ماتيريالس_ذاكرة_مؤقتة_بوت_ديكريبتيون_ماتيريالس` | `aws_encryption_sdk.caches.null.NullCryptoMaterialsCache.put_decryption_materials` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_نول_نول_كريبتو_ماتيريالس_ذاكرة_مؤقتة_بوت_ينكريبتيون_ماتيريالس` | `aws_encryption_sdk.caches.null.NullCryptoMaterialsCache.put_encryption_materials` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_نول_نول_كريبتو_ماتيريالس_ذاكرة_مؤقتة_جلب_ديكريبتيون_ماتيريالس` | `aws_encryption_sdk.caches.null.NullCryptoMaterialsCache.get_decryption_materials` | دالة |
| `اوس_ينكريبتيون_سدك_كاتشيس_نول_نول_كريبتو_ماتيريالس_ذاكرة_مؤقتة_جلب_ينكريبتيون_ماتيريالس` | `aws_encryption_sdk.caches.null.NullCryptoMaterialsCache.get_encryption_materials` | دالة |
| `اوس_ينكريبتيون_سدك_ماتيريالس_ماناجيرس_أساس_كريبتو_ماتيريالس_ماناجير` | `aws_encryption_sdk.materials_managers.base.CryptoMaterialsManager` | دالة |
| `اوس_ينكريبتيون_سدك_ماتيريالس_ماناجيرس_أساس_كريبتو_ماتيريالس_ماناجير_جلب_ينكريبتيون_ماتيريالس` | `aws_encryption_sdk.materials_managers.base.CryptoMaterialsManager.get_encryption_materials` | دالة |
| `اوس_ينكريبتيون_سدك_ماتيريالس_ماناجيرس_أساس_كريبتو_ماتيريالس_ماناجير_ديكريبت_ماتيريالس` | `aws_encryption_sdk.materials_managers.base.CryptoMaterialsManager.decrypt_materials` | دالة |
| `اوس_ينكريبتيون_سدك_ماتيريالس_ماناجيرس_افتراضي_افتراضي_كريبتو_ماتيريالس_ماناجير` | `aws_encryption_sdk.materials_managers.default.DefaultCryptoMaterialsManager` | دالة |
| `اوس_ينكريبتيون_سدك_ماتيريالس_ماناجيرس_افتراضي_افتراضي_كريبتو_ماتيريالس_ماناجير_جلب_ينكريبتيون_ماتيريالس` | `aws_encryption_sdk.materials_managers.default.DefaultCryptoMaterialsManager.get_encryption_materials` | دالة |
| `اوس_ينكريبتيون_سدك_ماتيريالس_ماناجيرس_افتراضي_افتراضي_كريبتو_ماتيريالس_ماناجير_ديكريبت_ماتيريالس` | `aws_encryption_sdk.materials_managers.default.DefaultCryptoMaterialsManager.decrypt_materials` | دالة |
| `اوس_ينكريبتيون_سدك_ماتيريالس_ماناجيرس_ديكريبتيون_ماتيريالس` | `aws_encryption_sdk.materials_managers.DecryptionMaterials` | دالة |
| `اوس_ينكريبتيون_سدك_ماتيريالس_ماناجيرس_ديكريبتيون_ماتيريالس_ريكويست` | `aws_encryption_sdk.materials_managers.DecryptionMaterialsRequest` | دالة |
| `اوس_ينكريبتيون_سدك_ماتيريالس_ماناجيرس_كاتشينج_كاتشينج_كريبتو_ماتيريالس_ماناجير` | `aws_encryption_sdk.materials_managers.caching.CachingCryptoMaterialsManager` | دالة |
| `اوس_ينكريبتيون_سدك_ماتيريالس_ماناجيرس_كاتشينج_كاتشينج_كريبتو_ماتيريالس_ماناجير_جلب_ينكريبتيون_ماتيريالس` | `aws_encryption_sdk.materials_managers.caching.CachingCryptoMaterialsManager.get_encryption_materials` | دالة |
| `اوس_ينكريبتيون_سدك_ماتيريالس_ماناجيرس_كاتشينج_كاتشينج_كريبتو_ماتيريالس_ماناجير_ديكريبت_ماتيريالس` | `aws_encryption_sdk.materials_managers.caching.CachingCryptoMaterialsManager.decrypt_materials` | دالة |
| `اوس_ينكريبتيون_سدك_ماتيريالس_ماناجيرس_ينكريبتيون_ماتيريالس` | `aws_encryption_sdk.materials_managers.EncryptionMaterials` | دالة |
| `اوس_ينكريبتيون_سدك_ماتيريالس_ماناجيرس_ينكريبتيون_ماتيريالس_ريكويست` | `aws_encryption_sdk.materials_managers.EncryptionMaterialsRequest` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح` | `aws_encryption_sdk.key_providers.base.MasterKey` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_إعداد` | `aws_encryption_sdk.key_providers.base.MasterKeyConfig` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_بروفيدير` | `aws_encryption_sdk.key_providers.base.MasterKeyProvider` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_بروفيدير_أضف_ماستير_مفاتيح_فروم_قائمة` | `aws_encryption_sdk.key_providers.base.MasterKeyProvider.add_master_keys_from_list` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_بروفيدير_أضف_ماستير_مفتاح` | `aws_encryption_sdk.key_providers.base.MasterKeyProvider.add_master_key` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_بروفيدير_أضف_ماستير_مفتاح_بروفيدير` | `aws_encryption_sdk.key_providers.base.MasterKeyProvider.add_master_key_provider` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_بروفيدير_أضف_ماستير_مفتاح_بروفيديرس_فروم_قائمة` | `aws_encryption_sdk.key_providers.base.MasterKeyProvider.add_master_key_providers_from_list` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_بروفيدير_إعداد` | `aws_encryption_sdk.key_providers.base.MasterKeyProviderConfig` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_بروفيدير_بروفيدير_يد` | `aws_encryption_sdk.key_providers.base.MasterKeyProvider.provider_id` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_بروفيدير_ديكريبت_بيانات_مفتاح` | `aws_encryption_sdk.key_providers.base.MasterKeyProvider.decrypt_data_key` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_بروفيدير_ديكريبت_بيانات_مفتاح_فروم_قائمة` | `aws_encryption_sdk.key_providers.base.MasterKeyProvider.decrypt_data_key_from_list` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_بروفيدير_ماستير_مفاتيح_فور_ينكريبتيون` | `aws_encryption_sdk.key_providers.base.MasterKeyProvider.master_keys_for_encryption` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_بروفيدير_ماستير_مفتاح` | `aws_encryption_sdk.key_providers.base.MasterKeyProvider.master_key` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_بروفيدير_ماستير_مفتاح_فور_ديكريبت` | `aws_encryption_sdk.key_providers.base.MasterKeyProvider.master_key_for_decrypt` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_بروفيدير_ماستير_مفتاح_فور_ينكريبت` | `aws_encryption_sdk.key_providers.base.MasterKeyProvider.master_key_for_encrypt` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_جينيرات_بيانات_مفتاح` | `aws_encryption_sdk.key_providers.base.MasterKey.generate_data_key` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_ديكريبت_بيانات_مفتاح` | `aws_encryption_sdk.key_providers.base.MasterKey.decrypt_data_key` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_ماستير_مفاتيح_فور_ينكريبتيون` | `aws_encryption_sdk.key_providers.base.MasterKey.master_keys_for_encryption` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_ونس_بيانات_مفتاح` | `aws_encryption_sdk.key_providers.base.MasterKey.owns_data_key` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_أساس_ماستير_مفتاح_ينكريبت_بيانات_مفتاح` | `aws_encryption_sdk.key_providers.base.MasterKey.encrypt_data_key` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_راو_راو_ماستير_مفتاح` | `aws_encryption_sdk.key_providers.raw.RawMasterKey` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_راو_راو_ماستير_مفتاح_إعداد` | `aws_encryption_sdk.key_providers.raw.RawMasterKeyConfig` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_راو_راو_ماستير_مفتاح_بروفيدير` | `aws_encryption_sdk.key_providers.raw.RawMasterKeyProvider` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_راو_راو_ماستير_مفتاح_ونس_بيانات_مفتاح` | `aws_encryption_sdk.key_providers.raw.RawMasterKey.owns_data_key` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_KMS_ماستير_مفتاح` | `aws_encryption_sdk.key_providers.kms.KMSMasterKey` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_KMS_ماستير_مفتاح_إعداد` | `aws_encryption_sdk.key_providers.kms.KMSMasterKeyConfig` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_KMS_ماستير_مفتاح_إعداد_كلينت_افتراضي` | `aws_encryption_sdk.key_providers.kms.KMSMasterKeyConfig.client_default` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_KMS_ماستير_مفتاح_بروفيدير_إعداد` | `aws_encryption_sdk.key_providers.kms.KMSMasterKeyProviderConfig` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_MRK_اوار_KMS_ماستير_مفتاح` | `aws_encryption_sdk.key_providers.kms.MRKAwareKMSMasterKey` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_MRK_اوار_KMS_ماستير_مفتاح_إعداد` | `aws_encryption_sdk.key_providers.kms.MRKAwareKMSMasterKeyConfig` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_MRK_اوار_KMS_ماستير_مفتاح_فاليدات_إعداد` | `aws_encryption_sdk.key_providers.kms.MRKAwareKMSMasterKey.validate_config` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_MRK_اوار_KMS_ماستير_مفتاح_ونس_بيانات_مفتاح` | `aws_encryption_sdk.key_providers.kms.MRKAwareKMSMasterKey.owns_data_key` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_MRK_اوار_ديسكوفيري_اوس_كمس_ماستير_مفتاح_بروفيدير` | `aws_encryption_sdk.key_providers.kms.MRKAwareDiscoveryAwsKmsMasterKeyProvider` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_MRK_اوار_ديسكوفيري_اوس_كمس_ماستير_مفتاح_بروفيدير_فاليدات_إعداد` | `aws_encryption_sdk.key_providers.kms.MRKAwareDiscoveryAwsKmsMasterKeyProvider.validate_config` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_MRK_اوار_صارم_اوس_كمس_ماستير_مفتاح_بروفيدير` | `aws_encryption_sdk.key_providers.kms.MRKAwareStrictAwsKmsMasterKeyProvider` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_MRK_اوار_صارم_اوس_كمس_ماستير_مفتاح_بروفيدير_فاليدات_فريد_مركس` | `aws_encryption_sdk.key_providers.kms.MRKAwareStrictAwsKmsMasterKeyProvider.validate_unique_mrks` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_أساس_KMS_ماستير_مفتاح_بروفيدير` | `aws_encryption_sdk.key_providers.kms.BaseKMSMasterKeyProvider` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_أساس_KMS_ماستير_مفتاح_بروفيدير_أضف_ريجيونال_كلينت` | `aws_encryption_sdk.key_providers.kms.BaseKMSMasterKeyProvider.add_regional_client` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_أساس_KMS_ماستير_مفتاح_بروفيدير_أضف_ريجيونال_كلينتس_فروم_قائمة` | `aws_encryption_sdk.key_providers.kms.BaseKMSMasterKeyProvider.add_regional_clients_from_list` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_أساس_KMS_ماستير_مفتاح_بروفيدير_فاليدات_إعداد` | `aws_encryption_sdk.key_providers.kms.BaseKMSMasterKeyProvider.validate_config` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_ديسكوفيري_اوس_كمس_ماستير_مفتاح_بروفيدير` | `aws_encryption_sdk.key_providers.kms.DiscoveryAwsKmsMasterKeyProvider` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_ديسكوفيري_اوس_كمس_ماستير_مفتاح_بروفيدير_فاليدات_إعداد` | `aws_encryption_sdk.key_providers.kms.DiscoveryAwsKmsMasterKeyProvider.validate_config` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_ديسكوفيري_صفّي` | `aws_encryption_sdk.key_providers.kms.DiscoveryFilter` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_صارم_اوس_كمس_ماستير_مفتاح_بروفيدير` | `aws_encryption_sdk.key_providers.kms.StrictAwsKmsMasterKeyProvider` | دالة |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_صارم_اوس_كمس_ماستير_مفتاح_بروفيدير_فاليدات_إعداد` | `aws_encryption_sdk.key_providers.kms.StrictAwsKmsMasterKeyProvider.validate_config` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_KDF_سويت` | `aws_encryption_sdk.identifiers.KDFSuite` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_KDF_سويت_ينبوت_طول` | `aws_encryption_sdk.identifiers.KDFSuite.input_length` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_الجوريثم_سويت` | `aws_encryption_sdk.identifiers.AlgorithmSuite` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_الجوريثم_سويت_الجوريثم_سويت_بيانات_طول` | `aws_encryption_sdk.identifiers.AlgorithmSuite.algorithm_suite_data_length` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_الجوريثم_سويت_جلب_حسب_يد` | `aws_encryption_sdk.identifiers.AlgorithmSuite.get_by_id` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_الجوريثم_سويت_ساف_إلى_ذاكرة_مؤقتة` | `aws_encryption_sdk.identifiers.AlgorithmSuite.safe_to_cache` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_الجوريثم_سويت_ميساج_يد_طول` | `aws_encryption_sdk.identifiers.AlgorithmSuite.message_id_length` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_الجوريثم_سويت_هل_سيجنينج` | `aws_encryption_sdk.identifiers.AlgorithmSuite.is_signing` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_الجوريثم_سويت_هل_كوميتينج` | `aws_encryption_sdk.identifiers.AlgorithmSuite.is_committing` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_الجوريثم_سويت_يد_اس_بايتات` | `aws_encryption_sdk.identifiers.AlgorithmSuite.id_as_bytes` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_اوثينتيكاتيون_سويت` | `aws_encryption_sdk.identifiers.AuthenticationSuite` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_تسلسل_يدينتيفير` | `aws_encryption_sdk.identifiers.SequenceIdentifier` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_سيرياليزاتيون_فيرسيون` | `aws_encryption_sdk.identifiers.SerializationVersion` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_كوميتمينت_بوليسي` | `aws_encryption_sdk.identifiers.CommitmentPolicy` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_كونتينت_AAD_نص` | `aws_encryption_sdk.identifiers.ContentAADString` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_كونتينت_نوع` | `aws_encryption_sdk.identifiers.ContentType` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_وبجيكت_نوع` | `aws_encryption_sdk.identifiers.ObjectType` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_ورابينج_الجوريثم` | `aws_encryption_sdk.identifiers.WrappingAlgorithm` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_ينكريبتيون_سويت` | `aws_encryption_sdk.identifiers.EncryptionSuite` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_ينكريبتيون_سويت_فاليد_كدف` | `aws_encryption_sdk.identifiers.EncryptionSuite.valid_kdf` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_ينكريبتيون_مفتاح_نوع` | `aws_encryption_sdk.identifiers.EncryptionKeyType` | دالة |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_ينكريبتيون_نوع` | `aws_encryption_sdk.identifiers.EncryptionType` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_AWS_ينكريبتيون_SDK_كلينت_خطأ` | `aws_encryption_sdk.exceptions.AWSEncryptionSDKClientError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_أقصى_ينكريبتيد_بيانات_مفاتيح_يكسيديد` | `aws_encryption_sdk.exceptions.MaxEncryptedDataKeysExceeded` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_إعداد_ميسماتش_خطأ` | `aws_encryption_sdk.exceptions.ConfigMismatchError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_اكتيون_نوت_الويد_خطأ` | `aws_encryption_sdk.exceptions.ActionNotAllowedError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_جينيرات_مفتاح_خطأ` | `aws_encryption_sdk.exceptions.GenerateKeyError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_ديكريبت_مفتاح_خطأ` | `aws_encryption_sdk.exceptions.DecryptKeyError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_ذاكرة_مؤقتة_خطأ` | `aws_encryption_sdk.exceptions.CacheError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_ذاكرة_مؤقتة_مفتاح_خطأ` | `aws_encryption_sdk.exceptions.CacheKeyError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_سيرياليزاتيون_خطأ` | `aws_encryption_sdk.exceptions.SerializationError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_كوستوم_ماكسيموم_قيمة_يكسيديد` | `aws_encryption_sdk.exceptions.CustomMaximumValueExceeded` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_ماستير_مفتاح_بروفيدير_خطأ` | `aws_encryption_sdk.exceptions.MasterKeyProviderError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_ماستير_مفتاح_خطأ` | `aws_encryption_sdk.exceptions.MasterKeyError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_مالفورميد_ارن_خطأ` | `aws_encryption_sdk.exceptions.MalformedArnError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_نوت_سوبورتيد_خطأ` | `aws_encryption_sdk.exceptions.NotSupportedError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_ونكنون_ريجيون_خطأ` | `aws_encryption_sdk.exceptions.UnknownRegionError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_ونكنون_يدينتيتي_خطأ` | `aws_encryption_sdk.exceptions.UnknownIdentityError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_ينفاليد_الجوريثم_خطأ` | `aws_encryption_sdk.exceptions.InvalidAlgorithmError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_ينفاليد_بروفيدير_يد_خطأ` | `aws_encryption_sdk.exceptions.InvalidProviderIdError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_ينفاليد_بيانات_مفتاح_خطأ` | `aws_encryption_sdk.exceptions.InvalidDataKeyError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_ينفاليد_مفتاح_يد_خطأ` | `aws_encryption_sdk.exceptions.InvalidKeyIdError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_ينكريبت_مفتاح_خطأ` | `aws_encryption_sdk.exceptions.EncryptKeyError` | دالة |
| `اوس_ينكريبتيون_سدك_يكسيبتيونس_ينكوريكت_ماستير_مفتاح_خطأ` | `aws_encryption_sdk.exceptions.IncorrectMasterKeyError` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ارن_ارن` | `aws_encryption_sdk.internal.arn.Arn` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ارن_ارن_إلى_نص` | `aws_encryption_sdk.internal.arn.Arn.to_string` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ارن_ارن_فروم_نص` | `aws_encryption_sdk.internal.arn.arn_from_str` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ارن_ارن_ينديكاتيس_مولتي_ريجيون_مفتاح` | `aws_encryption_sdk.internal.arn.Arn.indicates_multi_region_key` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ارن_هل_فاليد_مرك_ارن_نص` | `aws_encryption_sdk.internal.arn.is_valid_mrk_arn_str` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ارن_هل_فاليد_مرك_يدينتيفير` | `aws_encryption_sdk.internal.arn.is_valid_mrk_identifier` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ديبريكاتيون_ديبريكاتيد` | `aws_encryption_sdk.internal.deprecation.deprecated` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ستروكتوريس_ميساج_فرام_بودي` | `aws_encryption_sdk.internal.structures.MessageFrameBody` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ستروكتوريس_ميساج_فوتير` | `aws_encryption_sdk.internal.structures.MessageFooter` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ستروكتوريس_ميساج_نو_فرام_بودي` | `aws_encryption_sdk.internal.structures.MessageNoFrameBody` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ستروكتوريس_ميساج_هيدير_اوثينتيكاتيون` | `aws_encryption_sdk.internal.structures.MessageHeaderAuthentication` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ستروكتوريس_ينكريبتيد_بيانات` | `aws_encryption_sdk.internal.structures.EncryptedData` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_بودي_طول` | `aws_encryption_sdk.internal.formatting.body_length` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_ديسيرياليز_تاج` | `aws_encryption_sdk.internal.formatting.deserialize.deserialize_tag` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_ديسيرياليز_فرام` | `aws_encryption_sdk.internal.formatting.deserialize.deserialize_frame` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_ديسيرياليز_فوتير` | `aws_encryption_sdk.internal.formatting.deserialize.deserialize_footer` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_ديسيرياليز_نون_فراميد_قيم` | `aws_encryption_sdk.internal.formatting.deserialize.deserialize_non_framed_values` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_ديسيرياليز_هيدير` | `aws_encryption_sdk.internal.formatting.deserialize.deserialize_header` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_ديسيرياليز_هيدير_اوث` | `aws_encryption_sdk.internal.formatting.deserialize.deserialize_header_auth` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_ديسيرياليز_ورابيد_مفتاح` | `aws_encryption_sdk.internal.formatting.deserialize.deserialize_wrapped_key` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_ديسيرياليز_ينكريبتيد_بيانات_مفاتيح` | `aws_encryption_sdk.internal.formatting.deserialize.deserialize_encrypted_data_keys` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_فاليدات_هيدير` | `aws_encryption_sdk.internal.formatting.deserialize.validate_header` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_ونباك_قيم` | `aws_encryption_sdk.internal.formatting.deserialize.unpack_values` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_سيرياليز_سيرياليز_راو_ماستير_مفتاح_بريفيكس` | `aws_encryption_sdk.internal.formatting.serialize.serialize_raw_master_key_prefix` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_سيرياليز_سيرياليز_فرام` | `aws_encryption_sdk.internal.formatting.serialize.serialize_frame` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_سيرياليز_سيرياليز_فوتير` | `aws_encryption_sdk.internal.formatting.serialize.serialize_footer` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_سيرياليز_سيرياليز_نون_فراميد_أغلق` | `aws_encryption_sdk.internal.formatting.serialize.serialize_non_framed_close` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_سيرياليز_سيرياليز_نون_فراميد_افتح` | `aws_encryption_sdk.internal.formatting.serialize.serialize_non_framed_open` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_سيرياليز_سيرياليز_هيدير` | `aws_encryption_sdk.internal.formatting.serialize.serialize_header` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_سيرياليز_سيرياليز_هيدير_اوث` | `aws_encryption_sdk.internal.formatting.serialize.serialize_header_auth` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_سيرياليز_سيرياليز_ورابيد_مفتاح` | `aws_encryption_sdk.internal.formatting.serialize.serialize_wrapped_key` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_سيرياليز_سيرياليز_ينكريبتيد_بيانات_مفتاح` | `aws_encryption_sdk.internal.formatting.serialize.serialize_encrypted_data_key` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_سيفيرتيكست_طول` | `aws_encryption_sdk.internal.formatting.ciphertext_length` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_فوتير_طول` | `aws_encryption_sdk.internal.formatting.footer_length` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_هيدير_طول` | `aws_encryption_sdk.internal.formatting.header_length` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ينكريبتيون_كونتيكست_اسيمبل_كونتينت_اد` | `aws_encryption_sdk.internal.formatting.encryption_context.assemble_content_aad` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ينكريبتيون_كونتيكست_اقرأ_شورت` | `aws_encryption_sdk.internal.formatting.encryption_context.read_short` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ينكريبتيون_كونتيكست_اقرأ_نص` | `aws_encryption_sdk.internal.formatting.encryption_context.read_string` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ينكريبتيون_كونتيكست_ديسيرياليز_ينكريبتيون_كونتيكست` | `aws_encryption_sdk.internal.formatting.encryption_context.deserialize_encryption_context` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ينكريبتيون_كونتيكست_سيرياليز_ينكريبتيون_كونتيكست` | `aws_encryption_sdk.internal.formatting.encryption_context.serialize_encryption_context` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_اوثينتيكاتيون_سيجنير` | `aws_encryption_sdk.internal.crypto.authentication.Signer` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_اوثينتيكاتيون_سيجنير_حدّث` | `aws_encryption_sdk.internal.crypto.authentication.Signer.update` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_اوثينتيكاتيون_سيجنير_فروم_مفتاح_بايتات` | `aws_encryption_sdk.internal.crypto.authentication.Signer.from_key_bytes` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_اوثينتيكاتيون_سيجنير_فيناليز` | `aws_encryption_sdk.internal.crypto.authentication.Signer.finalize` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_اوثينتيكاتيون_سيجنير_مفتاح_بايتات` | `aws_encryption_sdk.internal.crypto.authentication.Signer.key_bytes` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_اوثينتيكاتيون_سيجنير_ينكوديد_بوبليك_مفتاح` | `aws_encryption_sdk.internal.crypto.authentication.Signer.encoded_public_key` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_اوثينتيكاتيون_فيريفير` | `aws_encryption_sdk.internal.crypto.authentication.Verifier` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_اوثينتيكاتيون_فيريفير_حدّث` | `aws_encryption_sdk.internal.crypto.authentication.Verifier.update` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_اوثينتيكاتيون_فيريفير_فروم_مفتاح_بايتات` | `aws_encryption_sdk.internal.crypto.authentication.Verifier.from_key_bytes` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_اوثينتيكاتيون_فيريفير_فروم_ينكوديد_بوينت` | `aws_encryption_sdk.internal.crypto.authentication.Verifier.from_encoded_point` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_اوثينتيكاتيون_فيريفير_فيريفي` | `aws_encryption_sdk.internal.crypto.authentication.Verifier.verify` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_اوثينتيكاتيون_فيريفير_مفتاح_بايتات` | `aws_encryption_sdk.internal.crypto.authentication.Verifier.key_bytes` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_بيانات_مفاتيح_ديريف_بيانات_ينكريبتيون_مفتاح` | `aws_encryption_sdk.internal.crypto.data_keys.derive_data_encryption_key` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_بيانات_مفاتيح_كالكولات_كوميتمينت_مفتاح` | `aws_encryption_sdk.internal.crypto.data_keys.calculate_commitment_key` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_ورابينج_مفاتيح_ورابينج_مفتاح` | `aws_encryption_sdk.internal.crypto.wrapping_keys.WrappingKey` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_ورابينج_مفاتيح_ورابينج_مفتاح_ديكريبت` | `aws_encryption_sdk.internal.crypto.wrapping_keys.WrappingKey.decrypt` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_ورابينج_مفاتيح_ورابينج_مفتاح_ينكريبت` | `aws_encryption_sdk.internal.crypto.wrapping_keys.WrappingKey.encrypt` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_يف_فرام_يف` | `aws_encryption_sdk.internal.crypto.iv.frame_iv` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_يف_نون_فراميد_بودي_يف` | `aws_encryption_sdk.internal.crypto.iv.non_framed_body_iv` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_يف_هيدير_اوث_يف` | `aws_encryption_sdk.internal.crypto.iv.header_auth_iv` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_يليبتيك_كورف_جينيرات_يك_سيجنينج_مفتاح` | `aws_encryption_sdk.internal.crypto.elliptic_curve.generate_ecc_signing_key` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_ينكريبتيون_ديكريبت` | `aws_encryption_sdk.internal.crypto.encryption.decrypt` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_ينكريبتيون_ديكريبتور` | `aws_encryption_sdk.internal.crypto.encryption.Decryptor` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_ينكريبتيون_ديكريبتور_حدّث` | `aws_encryption_sdk.internal.crypto.encryption.Decryptor.update` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_ينكريبتيون_ديكريبتور_فيناليز` | `aws_encryption_sdk.internal.crypto.encryption.Decryptor.finalize` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_ينكريبتيون_ينكريبت` | `aws_encryption_sdk.internal.crypto.encryption.encrypt` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_ينكريبتيون_ينكريبتور` | `aws_encryption_sdk.internal.crypto.encryption.Encryptor` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_ينكريبتيون_ينكريبتور_حدّث` | `aws_encryption_sdk.internal.crypto.encryption.Encryptor.update` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_ينكريبتيون_ينكريبتور_فيناليز` | `aws_encryption_sdk.internal.crypto.encryption.Encryptor.finalize` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_نص_وبس_إلى_بايتات` | `aws_encryption_sdk.internal.str_ops.to_bytes` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_نص_وبس_إلى_نص` | `aws_encryption_sdk.internal.str_ops.to_str` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_بالضبط_واحد_ارج_هل_نوت_لاشيء` | `aws_encryption_sdk.internal.utils.exactly_one_arg_is_not_none` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_بريب_تدفق_بيانات` | `aws_encryption_sdk.internal.utils.prep_stream_data` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_بريبار_بيانات_مفاتيح` | `aws_encryption_sdk.internal.utils.prepare_data_keys` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_جلب_اد_كونتينت_نص` | `aws_encryption_sdk.internal.utils.get_aad_content_string` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_ساورك_بيانات_مفتاح_طول_تشيك` | `aws_encryption_sdk.internal.utils.source_data_key_length_check` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_ستريمس_RO_تدفق` | `aws_encryption_sdk.internal.utils.streams.ROStream` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_ستريمس_RO_تدفق_اكتب` | `aws_encryption_sdk.internal.utils.streams.ROStream.write` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_ستريمس_تي_تدفق` | `aws_encryption_sdk.internal.utils.streams.TeeStream` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_ستريمس_تي_تدفق_اقرأ` | `aws_encryption_sdk.internal.utils.streams.TeeStream.read` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_ستريمس_ينسيستينت_ريدير_بايتات_IO` | `aws_encryption_sdk.internal.utils.streams.InsistentReaderBytesIO` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_ستريمس_ينسيستينت_ريدير_بايتات_IO_اقرأ` | `aws_encryption_sdk.internal.utils.streams.InsistentReaderBytesIO.read` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_سيجناتور_سيجناتور_بوليسي` | `aws_encryption_sdk.internal.utils.signature.SignaturePolicy` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_سيجناتور_فاليدات_سيجناتور_بوليسي_عند_ديكريبت` | `aws_encryption_sdk.internal.utils.signature.validate_signature_policy_on_decrypt` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_فاليدات_فرام_طول` | `aws_encryption_sdk.internal.utils.validate_frame_length` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_كوميتمينت_فاليدات_كوميتمينت_بوليسي_عند_ديكريبت` | `aws_encryption_sdk.internal.utils.commitment.validate_commitment_policy_on_decrypt` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_كوميتمينت_فاليدات_كوميتمينت_بوليسي_عند_ينكريبت` | `aws_encryption_sdk.internal.utils.commitment.validate_commitment_policy_on_encrypt` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_كونتينت_نوع` | `aws_encryption_sdk.internal.utils.content_type` | دالة |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_ميساج_يد` | `aws_encryption_sdk.internal.utils.message_id` | دالة |
| `اوس_ينكريبتيون_سدك_ينكريبتيون_SDK_كلينت` | `aws_encryption_sdk.EncryptionSDKClient` | دالة |
| `اوس_ينكريبتيون_سدك_ينكريبتيون_SDK_كلينت_إعداد` | `aws_encryption_sdk.EncryptionSDKClientConfig` | دالة |
| `اوس_ينكريبتيون_سدك_ينكريبتيون_SDK_كلينت_تدفق` | `aws_encryption_sdk.EncryptionSDKClient.stream` | دالة |
| `اوس_ينكريبتيون_سدك_ينكريبتيون_SDK_كلينت_ديكريبت` | `aws_encryption_sdk.EncryptionSDKClient.decrypt` | دالة |
| `اوس_ينكريبتيون_سدك_ينكريبتيون_SDK_كلينت_ينكريبت` | `aws_encryption_sdk.EncryptionSDKClient.encrypt` | دالة |
| `اوس_ينكريبتيون_سدك_ستريمينج_كلينت_FRAME_طول` | `aws_encryption_sdk.streaming_client.FRAME_LENGTH` | ثابت |
| `اوس_ينكريبتيون_سدك_ستريمينج_كلينت_LINE_طول` | `aws_encryption_sdk.streaming_client.LINE_LENGTH` | ثابت |
| `اوس_ينكريبتيون_سدك_ستريمينج_كلينت_MAX_NON_فراميد_SIZE` | `aws_encryption_sdk.streaming_client.MAX_NON_FRAMED_SIZE` | ثابت |
| `اوس_ينكريبتيون_سدك_ماتيريالس_ماناجيرس_افتراضي_ينكوديد_سيجنير_KEY` | `aws_encryption_sdk.materials_managers.default.ENCODED_SIGNER_KEY` | ثابت |
| `اوس_ينكريبتيون_سدك_ماتيريالس_ماناجيرس_كاتشينج_MAX_BYTES_PER_KEY` | `aws_encryption_sdk.materials_managers.caching.MAX_BYTES_PER_KEY` | ثابت |
| `اوس_ينكريبتيون_سدك_ماتيريالس_ماناجيرس_كاتشينج_MAX_ميساجيس_PER_KEY` | `aws_encryption_sdk.materials_managers.caching.MAX_MESSAGES_PER_KEY` | ثابت |
| `اوس_ينكريبتيون_سدك_مفتاح_بروفيديرس_كمس_USER_AGENT_سوفيكس` | `aws_encryption_sdk.key_providers.kms.USER_AGENT_SUFFIX` | ثابت |
| `اوس_ينكريبتيون_سدك_يدينتيفيرس_USER_AGENT_سوفيكس` | `aws_encryption_sdk.identifiers.USER_AGENT_SUFFIX` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ديفاولتس_FRAME_طول` | `aws_encryption_sdk.internal.defaults.FRAME_LENGTH` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ديفاولتس_LINE_طول` | `aws_encryption_sdk.internal.defaults.LINE_LENGTH` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ديفاولتس_MAX_BYTES_PER_KEY` | `aws_encryption_sdk.internal.defaults.MAX_BYTES_PER_KEY` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ديفاولتس_MAX_BYTE_ARRAY_SIZE` | `aws_encryption_sdk.internal.defaults.MAX_BYTE_ARRAY_SIZE` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ديفاولتس_MAX_FRAME_COUNT` | `aws_encryption_sdk.internal.defaults.MAX_FRAME_COUNT` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ديفاولتس_MAX_FRAME_SIZE` | `aws_encryption_sdk.internal.defaults.MAX_FRAME_SIZE` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ديفاولتس_MAX_GCM_كونتينت_SIZE` | `aws_encryption_sdk.internal.defaults.MAX_GCM_CONTENT_SIZE` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ديفاولتس_MAX_NON_فراميد_SIZE` | `aws_encryption_sdk.internal.defaults.MAX_NON_FRAMED_SIZE` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ديفاولتس_MAX_ميساجيس_PER_KEY` | `aws_encryption_sdk.internal.defaults.MAX_MESSAGES_PER_KEY` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ديفاولتس_ميساج_ID_طول` | `aws_encryption_sdk.internal.defaults.MESSAGE_ID_LENGTH` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ديفاولتس_ينكوديد_سيجنير_KEY` | `aws_encryption_sdk.internal.defaults.ENCODED_SIGNER_KEY` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_ديفاولتس_ينكودينج` | `aws_encryption_sdk.internal.defaults.ENCODING` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_MAX_FRAME_SIZE` | `aws_encryption_sdk.internal.formatting.deserialize.MAX_FRAME_SIZE` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_بيانات_مفاتيح_KEY_LABEL` | `aws_encryption_sdk.internal.crypto.data_keys.KEY_LABEL` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_بيانات_مفاتيح_L_C` | `aws_encryption_sdk.internal.crypto.data_keys.L_C` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_بيانات_مفاتيح_كوميت_LABEL` | `aws_encryption_sdk.internal.crypto.data_keys.COMMIT_LABEL` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_كريبتو_يف_MAX_FRAME_COUNT` | `aws_encryption_sdk.internal.crypto.iv.MAX_FRAME_COUNT` | ثابت |
| `اوس_ينكريبتيون_سدك_ينتيرنال_وتيلس_كوميتمينت_تراوبليشوتينج_URL` | `aws_encryption_sdk.internal.utils.commitment.TROUBLESHOOTING_URL` | ثابت |
