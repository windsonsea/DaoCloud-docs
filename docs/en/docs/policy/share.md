---
hide:
  - toc
---

# DaoCloud Product Personal Information Sharing and SDK List

On the official website we operate and in the services we directly provide, for purposes such as real-name authentication, payments, one-click login, and certification, certain personal information may be collected and shared with third-party platforms such as Alipay when the corresponding features are enabled, and the specific sharing is subject to the features you use, the scope of your authorization, and the SDKs actually enabled. In a customer deployment environment, whether such third-party SDKs are enabled or integrated and what information is shared are determined by the deployment environment operator and shall be separately disclosed; no such sharing occurs when the corresponding features are not enabled.

| Third Party Name | Types of Personal Information Collected | Purpose of Processing | Collection Method | Contact Information |
|------------------|-----------------------------------------|-----------------------|-------------------|---------------------|
| Alipay (China) Network Technology Co., Ltd. | Name, ID card information, device identifiers (IMEI, MEID, IMSI, BSSID, SSID, Android ID), device permissions (audio/video, call records, calendar, SMS, contacts, storage information, location information), network information (IP and gateway addresses, mask, DNS, WLAN access points, Wi-Fi access points and lists, RSSI, Bluetooth paired devices), device MAC address, sensor information (magnetic field sensor, gyroscope sensor, orientation sensor, accelerometer sensor, proximity sensor), application list | Real-name authentication, payment, Alipay | SDK collection, backend interface transmission | [Alipay Privacy Policy](https://render.alipay.com/p/yuyan/180020010001196791/preview.html?agreementId=AG00000132) |
| Alibaba Cloud Computing (Beijing) Co., Ltd. | Device name, device model, system version | One-click login and authentication via SMS verification | SDK collection, backend interface transmission | [Alibaba Cloud SMS Authentication SDK Privacy Policy](https://terms.alicdn.com/legal-agreement/terms/privacy_policy_full/20230922101800634/20230922101800634.html?spm=a2c4g.11186623.0.0.539641a6LKakLY) |

**Special Note**: For details on the specific personal information processing practices of the above-mentioned third parties, please refer to their published privacy policies or similar documents. It is possible that changes to data processing types may occur due to version upgrades, policy adjustments, etc. Please refer to their official statements for the latest information. The fields listed in this List may vary depending on the SDK version, system permission grants, and feature configuration; optional permissions are collected only after you authorize them, and you may refuse or withdraw authorization (which may affect the corresponding features).
