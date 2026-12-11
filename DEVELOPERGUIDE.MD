# Commerce 365 for Magento – PTE development best practices
 
## Contents
 
- [Purpose and scope](#purpose-and-scope)
- [Core principles](#core-principles)
- [Using the API codeunits](#using-the-api-codeunits)
- [Extending through interfaces](#extending-through-interfaces)
- [Event subscribers as a fallback](#event-subscribers-as-a-fallback)
- [Dependencies and upgrades](#dependencies-and-upgrades)
- [Checklist before shipping a PTE](#checklist-before-shipping-a-pte)
 
## Purpose and scope
 
A Per Tenant Extension (PTE) on Commerce 365 for Magento should call the public API codeunits for actions and plug in through public interfaces for custom behaviour; event subscribers are the fallback. Following these rules keeps a PTE working when Commerce 365 is upgraded.
 
This guide is for partners and NVision consultants who build customer-specific extensions on Commerce 365 for Magento (Core 102.3) and its add-on apps: B2B, Quote Request, Advanced Sales and External PIM. It covers only how to extend Commerce 365. General Business Central AL guidelines (naming, performance, permissions, testing) are out of scope.
 
## Core principles
 
Pick the extension point in this order; move down only when the level above cannot do the job.
 
1. **Configuration.** Check whether setup already covers the need: attribute mappings, order attributes, payment and shipment method mappings, inventory calculation method, item templates.
2. **API codeunit.** To read or change Commerce 365 data, or to start an action such as queueing a record or updating inventory, call a public `NC365 … API` codeunit.
3. **Public interface.** To replace or add behaviour Commerce 365 asks for (how an attribute value is computed, how inventory is calculated), extend the enum and implement its public interface.
4. **Event subscriber.** Only when no API or interface fits, subscribe to a public integration event in an `NC365 … Events` codeunit.
5. **Ask NVision.** If none of the above fits, request a new API procedure, interface or event. Do not work around the gap.
 
Rules that apply at every level:
 
- **Only use what is public.** Objects and procedures marked `Access = Internal` or `internal procedure` are not part of the contract. They can change or disappear in any release, even a minor one.
- **Do not write to Commerce 365 tables directly.** Inserting or modifying `NC365 Item`, `NC365 Queued Entry`, `NC365 Attribute Value` and similar records skips validation, hashing and queueing. Use the matching API procedure.
- **Do not call Magento yourself.** Commerce 365 holds the connection and credentials. Go through `NC365 Sync API` or the entity APIs, which reuse the configured connection, logging and retries.
- **Avoid obsolete members.** Anything marked `[Obsolete]` or `ObsoleteState = Pending` will be removed. Use the replacement named in the obsolete reason (for example `… V2`).
 
## Using the API codeunits
 
The API codeunits in the Core app (folder `APIs`, all `Access = Public`) are the stable way to read and change Commerce 365 data from a PTE. Their procedures validate input, fill in defaults and queue records for synchronisation, so a PTE never has to know the internal tables.
 
| Codeunit | ID | Use it to |
| --- | --- | --- |
| NC365 Attribute API | 11260727 | Create attributes, option values and groups; set, get, copy or clear item and variant attribute values; assign attribute sets |
| NC365 Category API | 11260756 | Create, update, move and delete categories; add items and variants to categories; look up categories by Magento or external ID |
| NC365 Contact API | 11260816 | Create and release a Commerce 365 contact; send a welcome email |
| NC365 Customer API | 11260749 | Create and release a Commerce 365 customer; set customer attribute values; read customers and addresses from Magento |
| NC365 Customer Group API | 11260758 | Get the Commerce 365 customer group for a code |
| NC365 Integration API | 11260692 | Queue a record for sync; get or set Magento IDs; manage sync exceptions; check whether a table is monitored |
| NC365 Inventory API | 11260732 | Calculate inventory; calculate and queue an inventory update; recalculate all inventory |
| NC365 Invoice API | 11260770 | Build and complete a Commerce 365 invoice from a posted document |
| NC365 Item API | 11260729 | Create Commerce 365 items, variants and store items; link configurable, related, up-sell, cross-sell and grouped items; descriptions; custom options; templates |
| NC365 Media API | 11260775 | Add an image by external URL to an item or variant |
| NC365 Order Attribute API | 11260818 | Create and remove order attributes |
| NC365 Price API | 11260807 | Verify, queue and clean price list lines for sync |
| NC365 Sales Order API | 11260734 | Read Magento orders; update or cancel staging orders; read and set staging order (line) attributes; update the order status in Magento |
| NC365 Setup API | 11260773 | Initialise Commerce 365; set app and Magento connection details |
| NC365 Shipment API | 11260771 | Build and complete a Commerce 365 shipment |
| NC365 Shipment Method API | 11260772 | Find the Commerce 365 shipment method for a Magento code |
| NC365 Staging Customer API | 11260831 | Read the attributes of a staging customer |
| NC365 Sync API | 11260691 | Build sync requests and send GET/PUT/POST calls to the Commerce 365 API; process sync results; check connection status |
| NC365 Website API | 11260740 | Get the public price customer and the items assigned to a website |
| NC365 Azure File Share API | 11260809 | List, read, upload and delete files on the configured Azure file share |
 
Guidelines:
 
- **Call the API, not the implementation.** For example, call `NC365 Integration API`.`QueueRecord(Item)` to queue an item; do not insert into `NC365 Queued Entry`.
- **Pick the most specific overload.** Many procedures take an optional variant code, store code or location code. Pass it rather than editing the global row afterwards.
- **Let the API raise its events.** Where an overload has a `RaiseEvents` parameter, keep it `true` unless you are inside a subscriber that would otherwise call itself.
- **Check the result.** Procedures that return `Boolean` (`Complete`, `SendPostRequestToAPI`, `UpdateMagentoSalesOrderStatus`) report failure through the return value; handle it.
- **Batch large jobs.** For bulk changes use the bulk procedures (`RecalculateInventory`, `CalculateAndUpdateInventory` with `UseTaskScheduler`) instead of looping over single-record calls.
 
Example: set a custom item attribute value through the API instead of writing the attribute value table.
 
```al
procedure SetWarrantyYears(ItemNo: Code[20]; Years: Integer)
var
    AttributeAPI: Codeunit "NC365 Attribute API";
begin
    AttributeAPI.SetAttributeValue(ItemNo, 'WARRANTY_YEARS', Years);
end;
```
 
## Extending through interfaces
 
Core exposes three public interfaces. Each is bound to an extensible enum: a PTE adds an enum value that points to its own codeunit, and the user selects that value in setup. Commerce 365 then calls the PTE's code at the right moment, without the PTE subscribing to anything.
 
| Interface | Extensible enum | Selected on | What it decides |
| --- | --- | --- | --- |
| NC365 Predefined Mapping V2 | NC365 Predef. Mapping Type V2 | Attribute, field *Predefined Mapping Type V2* | The value of an item or variant attribute, computed from BC data |
| NC365 Predef. Customer Mapping | NC365 Pred. Cust. Mapping Type | Customer Attribute, field *Predefined Mapping Type* | The value of a customer attribute, computed from BC data |
| NC365 Inventory Calc. Provider | NC365 Inventory Calc. Method | NC365 Setup, field *Inventory Calculation Method* | The available quantity sent to Magento per location, item and variant |
 
Guidelines for implementations:
 
- **Keep them side-effect free.** `GetValue` and `Calculate` only read and return. Do not modify records, commit or queue syncs from them.
- **Never error on missing data.** Exit without a value; an error blocks synchronization of the record.
- **Keep `GetAllowedDataTypes` honest.** List only the types your value fits, so users cannot pick a mismatching attribute type.
- **Use parameters instead of hard-coded codes.** If the value depends on a location, price group or language, declare a parameter so each attribute can set it.
- **Delegate when you only adjust the standard.** A custom inventory provider can call `NC365 Inventory API`.`CalculateInventory` and then apply its own rule, instead of copying the standard calculation.
 
## Event subscribers as a fallback
 
Use an event subscriber only when no interface covers the need. Interfaces give one clear owner per behaviour; events let several extensions change the same data in an order nobody controls, which is harder to test and support.
 
Commerce 365 publishes its integration events in dedicated codeunits named `NC365 … Events`.
 
Rules:
 
- **Prefer `OnAfter…` over `OnBefore…` with `Handled`.** Setting `Handled := true` switches off standard behaviour, including fixes in later releases. Use it only when you replace the behaviour **completely**, and check `Handled` first so you do not override another extension.
- **Change only what the event hands you.** Modify the `var` parameters (payload JSON, staging record, sales header); do not reach into other Commerce 365 tables.
- **Keep subscribers small.** Put logic in your own codeunit and call it from the subscriber. Use `SingleInstance` subscriber codeunits only when you need state across calls.
- **Do not commit, show UI or call Magento** from a subscriber. Subscribers often run inside the sync job queue or order import transaction.
- **Move to an interface when one appears.** Some events are already obsolete and replaced by interfaces (for example several sync events from 102.3). Watch the obsolete warnings after each upgrade.
 
Typical case where an event is the right tool: adding a custom field to the payload Commerce 365 sends to Magento.
 
## Dependencies and upgrades
 
Depend only on the Commerce 365 apps you actually use, at the lowest version that has the API, interface or event you need.
 
- **Core:** `Commerce 365 for Magento`, publisher `NVision Commerce Solutions B.V.`, id `6eeb7693-fd33-4df0-9fe4-cf975ed7f279`. Add B2B, Quote Request, Advanced Sales or External PIM only when the PTE uses their objects.
- **Object IDs:** keep enum values and objects in the PTE's own range. Core uses 11260662–11261199 and 11261420–11261459; never reuse IDs from those ranges.
- **Treat obsolete warnings as work items.** Build the PTE against each new Commerce 365 release before it reaches the tenant, and replace every obsolete API, enum value, interface or event it uses. Pending-obsolete members are removed in a later major release.
- **Pin behaviour to setup, not to code paths.** A PTE that selects its own enum value in setup keeps working when NVision changes the internal flow around it.
- **Do not copy Commerce 365 code.** A copied internal procedure stops receiving fixes. Call the API, or implement the interface and delegate to the API for the standard part.
 
## Checklist before shipping a PTE
 
- [ ] Every need was checked against setup first, then the API codeunits, then the public interfaces.
- [ ] All Commerce 365 data changes go through an `NC365 … API` codeunit; no direct writes to Commerce 365 tables.
- [ ] Custom behaviour is an enum extension on `NC365 Predef. Mapping Type V2`, `NC365 Pred. Cust. Mapping Type` or `NC365 Inventory Calc. Method` where one of them fits.
- [ ] Interface implementations implement every method, only read data, and never raise errors on missing data.
- [ ] Each remaining event subscriber has a short comment saying why no API or interface could be used.
- [ ] No `OnBefore…` subscriber sets `Handled` without checking it first.
- [ ] No internal or obsolete Commerce 365 object, procedure, enum value or event is used; the build shows no Commerce 365 obsolete warnings.
- [ ] No direct HTTP calls to Magento.
- [ ] Enum value and object IDs are in the PTE's own range.
- [ ] `app.json` lists only the Commerce 365 apps the PTE uses.
- [ ] Gaps in the public API are reported to NVision as feature requests.
 
