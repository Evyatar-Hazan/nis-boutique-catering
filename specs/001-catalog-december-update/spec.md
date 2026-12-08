# Feature Specification: December Catalog Update

## User Scenarios & Testing
### P1: View updated products
Customers see the approved new photos and text. #10 and #40 receive their first photo. #11 and #57 retain their first photo and gain a second. #23 leads with the new photo and retains the old one second. #12 shows only the replacement photo.
### P1: Order the new products
Customers find the 240 ₪ broccoli quiche immediately after #12 and the 300 ₪ soup at the end of החמים שלנו. Existing quinoa #73 stays after broccoli salad and gains approved text and a photo.
### Edge Cases
Old cached #12 imagery must not appear on a newly loaded page. Soup imagery is temporary.

## Requirements
Use the exact approved copy and prices. Exclude card mockups from site assets. Copy the approved photo files into the Drive images directory and preserve the supplied sources. Preserve unrelated catalog entries, UI, kosher copy and checkout behavior.

## Success Criteria
All nine product changes match the request and production displays the correct catalog, also in cart, checkout and WhatsApp text where applicable.
