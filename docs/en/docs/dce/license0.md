---
MTPE: windsonsea
date: 2026-10-26
hide:
  - toc
---

# DCE License Renewal and Activation

This page provides renewal and activation support for existing users who already hold a DCE license.

*[ESN]: Abbreviation for Electronic Serial Number. It is a unique identifier used to identify a device, typically consisting of eight characters.
*[DCE]: Abbreviation for DaoCloud Enterprise, a next-generation AI computing platform.

!!! info "📢 Tips"

    The offline authorization code is bound to the device ESN. Please keep the license key email safe and secure.
    You can contact the DaoCloud delivery team at any time for support, as we have saved all your license keys for you.

## Get the Device ESN

ESN is the unique device code of the cluster system. To obtain it, open DCE, click __Global Management__ -> __Settings__ -> __Licenses__ , click the __Manage License__ button to open the __Manage License__ page, and copy the ESN code.

![esn](https://docs.daocloud.io/daocloud-docs-images/docs/en/docs/dce/images/license02.png)

## Activate a License

Existing users who already hold a license key can obtain the device ESN and then activate it independently as follows, without going through the renewal process:

1. Open [Get an offline authorization code](https://license.daocloud.io/dce5-license), input the license key and the device ESN, and click __Get an offline authorization code__ .

    ![offline-auth-code](https://docs.daocloud.io/daocloud-docs-images/docs/images/license03.png)

2. Copy and paste the offline authorization code obtained in the previous step, and click __Activate Now__ .

## Renew License

If your license expires for any reason, you can follow the steps below to renew it.

### Recommended Approach

1. First, [clear the device code](https://qingflow.com/f/58604bf8). In the form, select __Remove ESN/Cluster ID__ and enter the [previous license key](https://license.daocloud.io/dce5-licenses). Once completed, click __SUBMIT__ .

    ![clear ESN](https://docs.daocloud.io/daocloud-docs-images/docs/en/docs/dce/images/esn.png)

2. Contact the DaoCloud delivery team to exchange the original license key for a new offline authorization code and activate it.

### Renew License by Modules

This method requires renewing the license for each installed module.
For example, an existing environment includes three modules: Container Management, Global Management, and Insight, each with its own license.
To do this, go to the [license page](https://qingflow.com/f/58604bf8) and select __Renew License__ for each module.

![renew](https://docs.daocloud.io/daocloud-docs-images/docs/en/docs/dce/images/extend.png)

## Reference Links

The pages you may frequently access in the process of the above renewal procedure are listed as follows:

[View license keys](https://license.daocloud.io/dce5-licenses){ .md-button }
[Get an offline authorization code](https://license.daocloud.io/dce5-license){ .md-button }
[Install DCE](../install/index.md){ .md-button }
