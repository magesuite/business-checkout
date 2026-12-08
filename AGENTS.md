# MageSuite_BusinessCheckout

## Overview

- Module: `MageSuite_BusinessCheckout`
- Namespace: `MageSuite\BusinessCheckout`
- Package: `creativestyle/magesuite-business-checkout`
- GitLab repo: `magesuite/business-checkout`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Sales`: `sales_order.customer_type`, order repository plugin, admin order view (the only declared sequence)
  - `Magento_Checkout`, `Magento_Quote`: layout processor, config provider, shipping information plugin, `quote.customer_type` (not declared)
  - `Magento_Customer`, `Magento_Eav`: the `customer_type` customer address attribute and the address edit form (not declared)
- Admin config: MageSuite tab, section `business_checkout`
- ACL: `MageSuite_BusinessCheckout::config_business_checkout`
- Config reader: `Helper/Configuration.php`
- Used by: `magesuite-theme-helpers` `ViewModel/Checkout/Placeholder/Shipping.php` reads the `customer_type` checkout field and `quote.customer_type` to hide `company` / `vat_id` in the server-rendered shipping placeholder

## Summary

Adds a "Customer Type" choice (Private / Business) to the checkout shipping address and the customer account address form, so B2B buyers can be told apart from private customers. In checkout the `company` and `vat_id` fields are shown only for Business. The chosen type is stored on the quote, copied to the order (`sales_order.customer_type`, exposed as an order extension attribute for the REST API and integrations) and shown in the admin order view, and it is saved on the customer address as the `customer_type` EAV attribute.

## Features

### 1. Customer type field in checkout

- Entry: `Processor/Layout/CustomerTypeField.php` (checkout `layoutProcessors` item `customTypeField`, `etc/frontend/di.xml`); `Model/ConfigProvider.php` (`business_checkout_config`); JS mixins in `view/frontend/requirejs-config.js`
- Config: `business_checkout/general/is_enabled` (store scope), default `0`
- Logic:
  - adds a select `customer_type` (sortOrder 5, options from `Model/Entity/Attribute/Source/CustomerType.php`: `private`, `business`) into `shipping-address-fieldset` with dataScope `shippingAddress.custom_attributes.customer_type`
  - `shipping-fields-toggle-mixin.js` (on `Magento_Checkout/js/view/shipping`) shows `company` and `vat_id` only while the value is `business`
  - `set-shipping-information-mixin.js` copies the custom attribute into `shippingAddress.extension_attributes.customer_type`, the only way it reaches the server
- Gotchas:
  - the processor merges with `array_merge_recursive`; the attribute is also in the `customer_register_address` form, which Magento's own checkout LayoutProcessor renders into the same fieldset. How both definitions combine was not verified
  - the JS checks `checkoutConfig.business_checkout_config === '1'`, i.e. the raw config string; a config value of another type would silently disable the toggle
  - the field exists only in the shipping step; billing address forms are untouched

### 2. Customer type on quote and order (LED-2222)

- Entry:
  - `Plugin/Checkout/Model/ShippingInformationManagement/SaveCustomerTypeInQuote.php`, before `saveAddressInformation()`, `etc/di.xml` (global), sortOrder 1
  - `Observer/AddCustomerTypeToOrder.php` on `sales_model_service_quote_submit_before` (global)
  - `Plugin/Sales/Api/OrderRepositoryInterface/AddCustomerTypeToOrderRepository.php`, after `get()` / `getList()` / `save()`, `etc/di.xml` (global), plugin name `disposal_fee_order_attribute`
  - admin: `Block/Adminhtml/Sales/Order/View/CustomerType.php` in `extra_customer_info` (`view/adminhtml/layout/sales_order_view.xml`)
- DB: `quote.customer_type`, `sales_order.customer_type` (varchar 32, `etc/db_schema.xml`); extension attribute `customer_type` on customer address, quote address and order (`etc/extension_attributes.xml`)
- Logic:
  - the quote plugin only sets the value on the active quote; it relies on `ShippingInformationManagement` saving the same quote instance afterwards
  - the observer copies it to the order only when the module is enabled and the quote has a value
  - `get()` / `getList()` expose the column as extension attribute `customer_type`
  - `afterSave()` writes the order's type to the logged-in customer's shipping address book entry when that address has none; errors are swallowed. Not gated by the enable flag
- Gotchas:
  - the plugin name `disposal_fee_order_attribute` is a leftover from another module; a plugin with the same name on `OrderRepositoryInterface` elsewhere would replace this one (none found in `vendor/creativestyle`). An older commit renamed a plugin because of a name clash with the packstation module

### 3. Customer type on customer addresses

- Entry: `Setup/Patch/Data/AddCustomerTypeAddressAttribute.php`; `Plugin/Customer/Block/Address/Edit/AddCustomerTypeToAddressForm.php`, after `\Magento\Customer\Block\Address\Edit::getNameBlockHtml()`, `etc/frontend/di.xml`, sortOrder 1; block `Block/Address/Edit/Field/CustomerType.php`
- Config: the form field shows only with `business_checkout/general/is_enabled`
- DB: customer address EAV attribute `customer_type` (varchar, select, user defined, default `private`), forms `adminhtml_customer_address`, `customer_address_edit`, `customer_register_address`
- Logic:
  - the frontend address edit form gets a `customer_type` select prepended before the name fields; Magento saves it through the `customer_address_edit` form
  - `etc/fieldset.xml` copies `customer_type` from a quote address to the customer address when checkout saves a new address book entry

## Known inaccuracies

- `etc/module.xml` sequences only `Magento_Sales`, although `Magento_Checkout`, `Magento_Quote` and `Magento_Customer` classes are used
- `README.md` holds only a Confluence link
- `view/adminhtml/templates/customer_type.phtml` and the option loop in `view/frontend/templates/address/edit/field/customer_type.phtml` echo values without escaping
- test fixture `Test/Integration/_files/products.php` sets `is_bulk_good`, copied from `magesuite-bulk-goods`

## Tests

- `Test/Integration/Observer/AddCustomerTypeToOrderTest.php`: type copied to the order when enabled, not when disabled
- `Test/Integration/Plugin/AddCustomerTypeToAddressFormTest.php`: field in `customer/address/edit`, attribute saved on an address
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-business-checkout/Test/` (run as in `mgs-cli`)
- Not covered: checkout JS mixins, quote plugin, order repository plugin
