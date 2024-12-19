The SMM/Tester supports a simple system for modifying messages. This was adapted to meet testing requirements and is functional but not a complete system for modifications. 

# Testing Transforms

These transforms can be tried out on the [SMM/Tester Message Modifier](https://florence.immregistries.org/tester/ModifyMessageServlet) .

# Custom Transforms

The custom transforms allow for complete control and change of the message, and can reference any of the randomly selected data made available by the scripting engine. In fact, these transformations form the basis for all other functions of the scripting engine.

A simple example is shown thus:

`PID-5.1=Smith`

In this example PID-5.1 is being set to Smith. The value there can also be removed:

`PID-5.1=`

If the segment is not found then no value is set. If the field or sub-field is not found in a segment then it is added. (Separators are added to the segment.)

## Referencing Repeats

Repeating fields can be referenced thus:

`PID-5.1#2=Smith`

This results in PID-5 looking like this:

`|Alger^Immanuel^^^^^L~Smith|`

Repeating segments can also be referenced as thus:

`RXA#2-1=Hello`

The parser reads down until it arrives at the second RXA, as it appears in the message, and sets the first field to Hello. 
Referencing nested repeats is a little more complicated, as the scripting engine does not know the actual structure of the message. But can be done as thus:

`RXA#2:RXR-1.2=Hello`

This indicates that the field is on the first RXR after the second RXA. Using this it’s possible to set the correct RXR whether or not the previous RXA has an RXR segment. 

The next example is a little more complex, but shows how OBX segments associated with a specific RXA segment can be set:

`RXA#2:OBX#3-5.3=HL70064`

## Referencing Sub-Component Fields

Sub-components can be referenced this way:

`PID-5.1.2=Le`

## Referencing all Fields

An asterisk may be used to indicate that all fields should be modified. This will modify all fields in all referenced segments within a message:

## Referencing Entire Segment

The entire segment may be set in one line, but be careful this sets everything after the segment name exactly as you indicate. 

`PID=Hello` results in `PIDHello`

This can be used to copy contents from one segment to another. 

`OBX#2=[OBX#1]`

This copy segment will only work on segments that are already created. If you need a segment then use the insert segment logic to put a new segment in before doing the copy. 

## Setting Random Value

Random values are available to be set on any field. (For example the scripting engine always selects a boy’s first name and it is available to be set anywhere in the message.) These random values can be accessed by placing the name of the value in brackets as thus:

PID-5.2=[BOY]

The following values are available for reference in the immunization context:

* PHONE, PHONE_AREA, PHONE_LOCAL
* LANGUAGE, LANGUAGE_LABEL
* ETHNICITY, ETHNICITY_LABEL
* RACE, RACE_LABEL
* SSN, MRN, WIC, MEDICAID
* BIRTH_ORDER, BIRTH_MULTIPLE
* DOB
* TODAY, NOW, NOW_NO_TIMEZONE
* YESTERDAY, DAY_BEFORE_YESTERDAY, THREE_DAYS_AGO
* FUTURE, TOMORROW, LONG_TIME_FROM_NOW
* CONTROL_ID
* MOTHER_MAIDEN
* FATHER
* MOTHER
* LAST, LAST_DIFFERENT
* SUFFIX
* GENDER
* BOY_OR_GIRL, GIRL, BOY
* ALIAS_BOY_OR_GIRL, ALIAS_GIRL, ALIAS_BOY
* VFC, VFC_LABEL
* GIRL_MIDDLE, BOY_MIDDLE, BOY_OR_GIRL_MIDDLE
* GIRL_MIDDLE_INITIAL, BOY_MIDDLE_INITIAL
* CITY, STREET, STATE, ZIP
* VAC1_DATE, VAC2_DATE, VAC3_DATE
* VAC1_CVX, VAC2_CVX, VAC3_CVX
* VAC1_CVX_LABEL, VAC2_CVX_LABEL, VAC3_CVX_LABEL
* VAC1_VACCINE_NAME, VAC2_VACCINE_NAME, VAC3_VACCINE_NAME
* VAC1_VACCINE_LOT, VAC2__VACCINE_LOT, VAC3_VACCINE_LOT
* VAC1_VACCINE_MVX, VAC2_VACCINE_MVX, VAC3_VACCINE_MVX
* VAC1_VACCINE_MANUFACTURE, VAC2_VACCINE_MANUFACTURE, VAC3_VACCINE_MANUFACTURE
* VAC1_TRADE_NAME, VAC2_TRADE_NAME, VAC3_TRADE_NAME
* VAC1_AMOUNT, VAC2 AMOUNT, VAC3 AMOUNT
* VAC1_VACCINE_ROUTE, VAC2 VACCINE_ROUTE, VAC3 VACCINE_ROUTE
* VAC1_VACCINE_SITE, VAC2 VACCINE_SITE, VAC3 VACCINE_SITE
* VAC1_VIS_PUB, VAC2 VIS_PUB, VAC3 VIS_PUB
* VAC1_VIS_PUB_CODE, VAC2 VIS_PUB, _CODE VAC3 VIS_PUB_CODE
* VAC1_VIS_PUB_DATE, VAC2_VIS_PUB_DATE, VAC3_VIS_PUB_DATE
* VAC1_VIS1_PUB_NAME, VAC2_VIS1_PUB_NAME, VAC3_VIS1_PUB_NAME
* VAC1_VIS1_PUB_CODE, VAC2_VIS1_PUB_CODE, VAC3_VIS1_PUB_CODE
* VAC1_VIS1_PUB_DATE, VAC2_VIS1_PUB_DATE, VAC3_VIS1_PUB_DATE
* COMBO_VIS1_PUB_NAME, COMBO_VIS1_PUB_NAME, COMBO_VIS1_PUB_NAME
* COMBO_VIS1_PUB_CODE, COMBO_VIS1_PUB_CODE, COMBO_VIS1_PUB_CODE
* COMBO_VIS1_PUB_DATE, COMBO_VIS1_PUB_DATE, COMBO_VIS1_PUB_DATE
* ENTERED_BY_FIRST, ENTERED_BY_LAST, ENTERED_BY_MIDDLE, ENTERED_BY_NPI, 
* ORDERED_BY_FIRST, ORDERED_BY_LAST, ORDERED_BY_MIDDLE, ORDERED_BY_NPI, 
* ADMIN_BY_FIRST, ADMIN_BY_LAST, ADMIN_BY_MIDDLE, ADMIN_BY_NPI, 
* RESPONSIBLE_ORG_NAME, RESPONSIBLE_ORG_ID, 
* ADMIN_ORG_1_NAME, ADMIN_ORG_1_ID, 
* ADMIN_ORG_2_NAME, ADMIN_ORG_2_ID,


## Setting Connection Values

When sending to a system that supports a transport layer protocol that needs additional identification parameters, such as in a CDC WSDL interface, these can be made available for transforms:

* USERID
* PASSWORD
* FACILITYID
* FILENAME
* OTHERID

## Mapping Values

Values within the message can be mapped from one value to another and default values set when field are blank:

`PID-8=[MAP 'M'=>'Male', 'F'=>'Female', DEFAULT='Unknown']`

In this map M and F are turned into full names and if nothing is in the field the value Unknown is placed. If there are any other values in this besides M, F or empty then nothing is changed. 

Matching of the values is not case sensitive but case is preserved in values that are se

## Truncating Values

Values can be arbitrarily shortened, as thus:

`PID-5.1=[TRUNC 2]`

The field will not be longer than 2 characters.

## Data Type Modification

This is a catchall for modifying the message in ways that are not defined elsewhere. The only example is as such:

`[MODIFY dtm for webiz]`

This modifies the DTM datatype so that it meets the requirements of a non-compliant HL7 server. 

This could be extended to make standard modifications to fields in order to test common incorrect formats for data types. 

## Clearing Fields

This method removes values in a field with one command. There are three different versions:

* Clear segment
* Clear field (all repeats)
* Clear field (only one repeat)
* Clear component

`CLEAR PID`

`CLEAR PID-5`

`CLEAR PID-5#1`

`CLEAR PID-5.2`

## Clean Message

This method works on the entire message by removing extra separators that are no longer needed. All the transformations so far referenced will add separators as needed but do not remove them. This command can be used to clean all this up:

`clean`

A variation of this will also remove the very last separator at the end of each segment. (Some HL7 systems cannot process messages with a final separator on a segment line.)

`clean no last slash`

## Fix Message

Problems might exist in the message that need to be fixed. For example there can be un-escaped ampersands and escaped characters. This is not a problem that is expected in testing, either the values are escaped properly or the tester is inducing the problem for negative testing. This command is used when sending real data that may have these issues:

`fix ampersand`

`fix escape`

The first one removes any ampersands in files. The second one removes escape characters. These should not be used in messages where ampersands and escape characters are expected to be used. 

AT one time, some systems could accept a mother's maiden name without the mother's first name also indicated. If the mother's maiden name is indicated but not the first name, then this attempts to find the mother's name in NK1 and add it, or if not able to do this to clear the entire value in PID-6. 

## Adding Segments

Segments can be added to a message. As the scripting engine has no concept of what should be in a segment, it will be blank. Here are examples of how a segment can be added:

`insert segment PV1 after PID`

`insert segment PV1 before NK1`

`insert segment RXR after RXA#2`

`insert segment PV1 last`

`insert segment BHS first`

`insert segment NK1 after PID if missing`

Here is how the commands are interpreted:

* After means after the segment specified. That segment is found and then the new segment is place immediately after. 
* Before means before the segment specified. That segment is found and the new segment is placed immediately before. 
* Last means the segment should be placed at the end of the message.
* First means the segment should be placed at the beginning of the message. 
* If missing modifies the command such that if the segment is already there it won’t be added again. 

## Removing Segments

Segments can also be removed as such:

`remove segment PID`

`remove segment RXA#2`

## Removing Repeatable Field

Fields that repeat can be removed based on a value found in the repeat. This example removes the Medicaid Number from the list of patient identifiers. This is used when a receiving system cannot process a certain type of repeat. 

`remove repeat PID-3.5 valued MA'


## Removing Observations

Observations take some special handling, and can be removed as following:

`remove observation 64994-7`

This will remove any OBX segments in the message that have a value of 64994-7 in OBX-3.1. 

This was added to solve a problem in production where receiving systems could not process certain types of observations. It does not fix the other observations set ids that may now be missing one number. (Perhaps it should though.)

An observation with no value in OBX-5 can also be removed thus:

`remove empty observation`

## Special Age Modifiers

Any of these commands listed above can be modified with the following:

* if 18+
* if 19+
* if 18-
* if 19-

This means that the transformation will only take affect if the patient’s age is satisfied. This is used in production systems where the receiver sets requirements for certain fields based on the age of the patient.

## Special Vaccine Modifiers

Any of these commands listed above can be modified with the following:

* `if administered`
  * and `RXA-9` is equal to `00`
* `if historical`
  * and `RXA-9` is equal to `01` or `02` or `03` or `04` or `05` or `06` or `07` or `08`
* `if refusal`
  * and `RXA-9` is blank and `RXA-20` is equal to `RE`
* `if non-admin`
  * and `RXA-9` is blank and `RXA-20` is equal to `NA`

This means that the transformation will only take affect if the values in `RXA-9` and `RXA-9` meet the associated requirements.

## Concatenation

Text can be appended to fields using the `+=` operator:

`PID-5.1+=Burke`

If the existing PID-5.1 field is set to `Caspar`, after the concatenation transformation it will be set to `CasparBurke`.

Other fields can also be referenced in a concatenation, such as:

`PID-5.1=[PID-5.2]`






# Procedures

## Subset grid of procedures



|                      | **First Name** | **Middle Name** | **Last Name** | **Mother's Maiden Name** | **Mother's First Name** | **Street Address Line 1** | **City** | **Email** | **Phone** |
| -------------------- | -------------- | --------------- | ------------- | ----------------------- | ----------------------- | ------------------------- | -------- | --------- | --------- |
| **[Alternative Vowels](#alternative-vowels)** | [link](#first-name-alternative-vowels) | [link](#middle-name-alternative-vowels) | [link](#last-name-alternative-vowels) | [link](#mothers-maiden-name-alternative-vowels) | [link](#mothers-first-name-alternative-vowels) | [link](#address-street-alternative-vowels) | [link](#address-city-alternative-vowels) | [link](#email-alternative-vowels) | |
| **[Add Alternative Beginnings](#alternative-beginnings)** | [link](#first-name-add-alternative-beginnings) | [link](#middle-name-add-alternative-beginnings) | [link](#last-name-add-alternative-beginnings) | [link](#mothers-maiden-name-add-alternative-beginnings) | [link](#mothers-first-name-add-alternative-beginnings) | [link](#address-street-add-alternative-beginnings) | [link](#address-city-add-alternative-beginnings) | [link](#email-add-alternative-beginnings) | |
| **[Alternative Endings](#alternative-endings)** | [link](#first-name-alternative-endings) | [link](#middle-name-alternative-endings) | [link](#last-name-alternative-endings) | [link](#mothers-maiden-name-alternative-endings) | [link](#mothers-first-name-alternative-endings) | [link](#address-street-alternative-endings) | [link](#address-city-alternative-endings) | [link](#email-alternative-endings) | |
| **[Add Variation](#add-variation)** | [link](#first-name-add-variation) | [link](#middle-name-add-variation) | [link](#last-name-add-variation) | [link](#mothers-maiden-name-add-variation) | [link](#mothers-first-name-add-variation) | [link](#address-street-add-variation) | [link](#address-city-add-variation) | [link](#email-add-variation) | |
| **[Typo](#typo)** | [link](#first-name-typo) | [link](#middle-name-typo) | [link](#last-name-typo) | [link](#mothers-maiden-name-typo) | [link](#mothers-first-name-typo) | [link](#address-street-typo) | [link](#address-city-typo) | [link](#email-typo) | [link](#phone-typo) |
| **Change** | [link](#first-name-change) | [link](#middle-name-change) | [link](#last-name-change) | [link](#mothers-maiden-name-change) | [link](#mothers-first-name-change) | [link](#address-street-change) | [link](#address-city-change) | [link](#email-change) | [link](#phone-change) |
| **Repeated Consonants** | [link](#first-name-repeated-consonants) | [link](#middle-name-repeated-consonants) | [link](#last-name-repeated-consonants) | [link](#mothers-maiden-name-repeated-consonants) | [link](#mothers-first-name-repeated-consonants) | [link](#address-street-repeated-consonants) | [link](#address-city-repeated-consonants) | [link](#email-repeated-consonants) | |
| **Hyphenate Variation** | [link](#first-name-hyphenate-variation) | [link](#middle-name-hyphenate-variation) | [link](#last-name-hyphenate-variation) | [link](#mothers-maiden-name-hyphenate-variation) | [link](#mothers-first-name-hyphenate-variation) | [link](#address-street-hyphenate-variation) | [link](#address-city-hyphenate-variation) | [link](#email-hyphenate-variation) | |
| **[Alternative Spellings](#alternative-spellings)** | [link](#first-name-alternative-spellings) | [link](#middle-name-alternative-spellings) | [link](#last-name-alternative-spellings) | [link](#mothers-maiden-name-alternative-spellings) | [link](#mothers-first-name-alternative-spellings) | [link](#address-street-alternative-spellings) | [link](#address-city-alternative-spellings) | | |
| **[Transpose Typo](#transpose-typo)** | [link](#first-name-transpose) | [link](#middle-name-transpose) | [link](#last-name-transpose) | [link](#mothers-maiden-name-transpose) | [link](#mothers-first-name-transpose) | [link](#address-street-transpose) | [link](#address-city-transpose) | [link](#email-transpose) | [link](#phone-transpose) |
| **[Letter to Number Typo](#letter-to-number-typo)** | [link](#first-name-letter-to-number) | [link](#middle-name-letter-to-number) | [link](#last-name-letter-to-number) | [link](#mothers-maiden-name-letter-to-number) | [link](#mothers-first-name-letter-to-number) | [link](#address-street-letter-to-number) | [link](#address-city-letter-to-number) | [link](#email-letter-to-number) | [link](#phone-letter-to-number) |
| **[Number to Letter Typo](#number-to-letter-typo)** | [link](#first-name-number-to-letter) | [link](#middle-name-number-to-letter) | [link](#last-name-number-to-letter) | [link](#mothers-maiden-name-number-to-letter) | [link](#mothers-first-name-number-to-letter) | [link](#address-street-number-to-letter) | [link](#address-city-number-to-letter) | [link](#email-number-to-letter) | [link](#phone-number-to-letter)  |
| **[Random Typo](#random-typo)** | [link](#first-name-random-typo) | [link](#middle-name-random-typo) | [link](#last-name-random-typo) | [link](#mothers-maiden-name-random-typo) | [link](#mothers-first-name-random-typo) | [link](#address-street-random-typo) | [link](#address-city-random-typo) | [link](#email-random-typo) | [link](#phone-random-typo) |
| **[Alternative Ending Vowels](#alternative-ending-vowels)** | [link](#first-name-alternative-ending-vowels) | [link](#middle-name-alternative-ending-vowels) | [link](#last-name-alternative-ending-vowels) | [link](#mothers-maiden-name-alternative-ending-vowels) | [link](#mothers-first-name-alternative-ending-vowels) | [link](#address-street-alternative-ending-vowels) | [link](#address-city-alternative-ending-vowels) | [link](#email-alternative-ending-vowels) | |
| **[Special Characters](#special-characters)** | [link](#first-name-special-characters) | [link](#middle-name-special-characters) | [link](#last-name-special-characters) | [link](#mothers-maiden-name-special-characters) | [link](#mothers-first-name-special-characters) | [link](#address-street-special-characters) | [link](#address-city-special-characters) | [link](#email-special-characters) | |
| **[Special Characters Extended](#special-characters-extended)** | [link](#first-name-special-characters-extended) | [link](#middle-name-special-characters-extended) | [link](#last-name-special-characters-extended) | [link](#mothers-maiden-name-special-characters-extended) | [link](#mothers-first-name-special-characters-extended) | [link](#address-street-special-characters-extended) | [link](#address-city-special-characters-extended) | [link](#email-special-characters-extended) | |








## Add Funding Eligibility to all RXA

`run procedure ADD_FUNDING_ELGIBILITY_TO_ALL_RXA`

Adds a default OBX segment to any ORC/RXA segment group that does not have an OBX that contains = `|64994-7`. 

`OBX|1|CE|64994-7^Vaccine funding program eligibility category^LN|1|V01^Not VFC eligible^HL70064||||||F|||20150817|||VXC40^Eligibility captured at the immunization level^CDCPHINVS|`

## Add OBX for Funding Eligibility to all Administered RXA

`run procedure ADD_OBX_FOR_FUNDING_ELIGIBILITY_TO_ALL_ADMINISTERED_RXA`Adds a default OBX segment to any ORC/RXA segment group, where RXA-9 = `00` and that does not have an OBX that contains = `|64994-7`.

`OBX|%d|CE|64994-7^Vaccine funding program eligibility category^LN|%d|V01^Not VFC eligible^HL70064||||||F|||20150817|||VXC40^Eligibility captured at the immunization level^CDCPHINVS|`

The OBX-2 value is calculated by adding 1 to the previous OBX-2 value. If there is no previous OBX-2 value or it cannot be parsed as a number then it puts in the count of OBX up to that point. It does not modify any OBX values in other OBX segments that may be present already in the message. 

## Add OBX for Funding Eligibility to all RXA

`run procedure ADD_OBX_FOR_FUNDING_ELIGIBILITY_TO_ALL_RXA`

Adds a default OBX segment to any ORC/RXA segment group that does not have an OBX that contains = `|64994-7`.

`OBX|%d|CE|64994-7^Vaccine funding program eligibility category^LN|%d|V01^Not VFC eligible^HL70064||||||F|||20150817|||VXC40^Eligibility captured at the immunization level^CDCPHINVS|`

The OBX-2 value is calculated by adding 1 to the previous OBX-2 value. If there is no previous OBX-2 value or it cannot be parsed as a number then it puts in the count of OBX up to that point. It does not modify any OBX values in other OBX segments that may be present already in the message. 

## Add OBX for Funding Source to all Administered RXA

`run procedure ADD_OBX_FOR_FUNDING_SOURCE_TO_ALL_ADMINISTERED_RXA`

Adds a default OBX segment to any ORC/RXA segment group, where RXA-9 = `00` and that does not have an OBX that contains = `|30963-3`.

`OBX|%d|CE|30963-3^Vaccine Funding Source^LN|%d|VXC50^Public^CDCPHINVS||||||F|`

The OBX-2 value is calculated by adding 1 to the previous OBX-2 value. If there is no previous OBX-2 value or it cannot be parsed as a number then it puts in the count of OBX up to that point. It does not modify any OBX values in other OBX segments that may be present already in the message. 


## Add OBX for Funding Source to all RXA

`run procedure ADD_OBX_FOR_FUNDING_SOURCE_TO_ALL_RXA`

Adds a default OBX segment to any ORC/RXA segment group that does not have an OBX that contains = `|30963-3`.

`OBX|%d|CE|30963-3^Vaccine Funding Source^LN|%d|VXC50^Public^CDCPHINVS||||||F|`

The OBX-2 value is calculated by adding 1 to the previous OBX-2 value. If there is no previous OBX-2 value or it cannot be parsed as a number then it puts in the count of OBX up to that point. It does not modify any OBX values in other OBX segments that may be present already in the message. 

## Address City Add Variation

`run procedure ADDRESS_CITY_ADD_VARIATION`

[See Add Variation](#add-variation)

## Address City Add Alternative Beginnings

`run procedure ADDRESS_CITY_ALTERNATIVE_BEGINNINGS`

[See Alternative Beginnings](#alternative-beginnings)

## Address City Alternative Endings

`run procedure ADDRESS_CITY_ALTERNATIVE_ENDINGS`

[See Alternative Endings](#alternative-endings)

## Address City Alternative Ending Vowels

`run procedure ADDRESS_CITY_ALTERNATIVE_ENDING_VOWELS`

[See Alternative Ending Vowels](#alternative-ending-vowels)

## Address City Alternative Spellings

`run procedure ADDRESS_CITY_ALTERNATIVE_SPELLINGS`

Since U.S. city names with existing alternative spellings are rather rare, the eligible list mostly contains common misspellings, such as `Pittsburgh` and `Pittsburg`.

[See Alternative Spellings](#alternative-spellings)

## Address City Alternative Vowels

`run procedure ADDRESS_CITY_ALTERNATIVE_VOWELS`

[See Alternative Vowels](#alternative-vowels)

## Address City Change

`run procedure ADDRESS_CITY_CHANGE`

Changes the city name to a random city name. Thet name will be replaced without inspection.

Example:

|Input|Output|
|-----|------|
|Orlando|Las Vegas|
|Charleston|Chicago|

## Address City Hyphenate Variation

`run procedure ADDRESS_CITY_HYPHENATE_VARIATION`

Will cycle a city name that has a dash to separate two names to a space separating the same two names and vice-versa. If there are not two names then a new city name will be appended separated by a dash. Case is preserved if all upper or lower case, otherwise the first letters of each name are capitalized. 

|Input|Output|
|-----|------|
|Twin-Cities|Twin Cities|
|Martha's Vineyard|Martha's-Vineyard|
|Madison|Madison-Newark|

## Address City Repeated Consonants

`run procedure ADDRESS_CITY_REPEATED_CONSONANTS`

This duplicates consonants that are found in the city . This will do nothing if the name has no consonants. The algorithm will duplicate any consonant, but gives preferences 3 times higher to a subset of consonants that are probably more often found doubled in names. 

Examples:

|Input|Output|
|-----|------|
|New York City|New York Citty|
|Madison|Madisson|
|Houston|Houstton|

## Address City Typo

`run procedure ADDRESS_CITY_TYPO`

[See Typo](#typo)

## Address City Transpose

`run procedure ADDRESS_CITY_TRANSPOSE`

[See Transpose Typo](#transpose-typo)

## Address City Letter to Number

`run procedure ADDRESS_CITY_LETTER_TO_NUMBER`

[See Letter to Number Typo](#letter-to-number-typo)

## Address City Number to Letter

`run procedure ADDRESS_CITY_NUMBER_TO_LETTER`

[See Number to Letter Typo](#number-to-letter-typo)

## Address City Random Typo

`run procedure ADDRESS_CITY_RANDOM_TYPO`

[See Random Typo](#random-typo)

## Address City Special Characters

`run procedure ADDRESS_CITY_SPECIAL_CHARACTERS`

[See Special Characters](#special-characters)

## Address City Special Characters Extended

`run procedure ADDRESS_CITY_SPECIAL_CHARACTERS_EXTENDED`

[See Special Characters Extended](#special-characters-extended)

## Address Street Add Alternative Beginnings

`run procedure ADDRESS_STREET_ALTERNATIVE_BEGINNINGS`

[See Alternative Beginnings](#alternative-beginnings)

## Address Street Add Variation

`run procedure ADDRESS_STREET_ADD_VARIATION`

[See Add Variation](#add-variation)

## Address Street Alternative Endings

`run procedure ADDRESS_STREET_ALTERNATIVE_ENDINGS`

[See Alternative Endings](#alternative-endings)

## Address Street Alternative Ending Vowels

`run procedure ADDRESS_STREET_ALTERNATIVE_ENDING_VOWELS`

[See Alternative Ending Vowels](#alternative-ending-vowels)

## Address Street Alternative Spellings

`run procedure ADDRESS_STREET_ALTERNATIVE_SPELLINGS`

Uses the last name list to check alternative spelling eligibility and to swap an ineligible name to an eligible one.

[See Alternative Spellings](#alternative-spellings)

## Address Street Alternative Vowels

`run procedure ADDRESS_STREET_ALTERNATIVE_VOWELS`

[See Alternative Vowels](#alternative-vowels)

## Address Street Change

`run procedure ADDRESS_STREET_CHANGE`

This will change the name of the street the address indicates. This is not as good as was hoped for, such as picking a new name that might be a variation of the original one. The biggest impediment is that the address is not a real address, so it's not possible to vary it in a way that keeps it as a mailable address. 

The function assumes that the street is in this format [street_number] [street_name] [street_type]. The street name will be replaced without inspection.

Example:

|Input|Output|
|-----|------|
|1562 Weerijnen Ln|1562 Meurne Ln|

## Address Street Hyphenate Variation

`run procedure ADDRESS_STREET_HYPHENATE_VARIATION`

Will append a random hyphenated street name to the existing street name.

|Input|Output|
|-----|------|
|123 Main St.|123 Main-King St.|

## Address Street Repeated Consonants

`run procedure ADDRESS_STREET_REPEATED_CONSONANTS`

This duplicates consonants that are found in the street address. This will do nothing if the address has no consonants. The algorithm will duplicate any consonant, but gives preferences 3 times higher to a subset of consonants that are probably more often found doubled in names. 

Examples:

|Input|Output|
|-----|------|
|1562 Weerijnen Ln|1562 Weerrijnen Ln|
|123 Main St.|123 Main Sst.|

## Address Street Typo

`run procedure ADDRESS_STREET_TYPO`

This uses the standard typo logic to introduce one issue into the street. This will ensure it is slightly different, but mostly the same. 

|Input|Output|
|-----|------|
|1562 Weerijnen Ln|1562 Weerijnen Lm|

[See Typo](#typo)

## Address Street Transpose

`run procedure ADDRESS_STREET_TRANSPOSE`

[See Transpose Typo](#transpose-typo)

## Address Street Letter to Number

`run procedure ADDRESS_STREET_LETTER_TO_NUMBER`

[See Letter to Number Typo](#letter-to-number-typo)

## Address Street Number to Letter

`run procedure ADDRESS_STREET_NUMBER_TO_LETTER`

[See Number to Letter Typo](#number-to-letter-typo)

## Address Street Random Typo

`run procedure ADDRESS_STREET_RANDOM_TYPO`

[See Random Typo](#random-typo)

## Address Street Special Characters

`run procedure ADDRESS_STREET_SPECIAL_CHARACTERS`

[See Special Characters](#special-characters)

## Address Street Special Characters Extended

`run procedure ADDRESS_STREET_SPECIAL_CHARACTERS_EXTENDED`

[See Special Characters Extended](#special-characters-extended)

## Administrative Sex Variation

`run procedure ADMINISTRATIVE_SEX_VARIATION`

Allows for switching between `M` and `F`.  If you want to use the value `U`, then start the first test message on `U` and it will transition to `F`. If you leave the field blank then it will go to `U`. 

## Anonymize and Update Record

`run procedure ANONYMIZE_AND_UPDATE_RECORD`

The purpose of this procedure is to modify the message so that the patient identifying information has been changed so that the patient will likely not match with this same message sent previously. The other change is to move foward all the dates of the message so that it appears this message was generated yesterday. This ensures that example message do not appear to be dated, but rather to represent recent events. 

Fields Modified

|Field|Modification|
|-----|------------|
|MSH-7 Date/Time of Message|The date is moved forward to represent yesterday's date, hereafter referred to as 'message date'|
|PID-7 Date/Time of Birth|The date is moved forward in time the same number of days as the message date|
|PID-3 Patient Identifier List|The medical record nubmer is assumed to be in the first repetition and if present is replaced with a newly randomly generated medical record number|
|PID-5.1 Patient Name - Family Name|If present, a newly randomized last name, usually a US county name, appended with 'AIRA'|
|PID-5.2 Patient Name - Given Name|If present, a newly randomized girl name, if PID-8 Administered Sex is F, otherwise it is given a newly randomized boy name|
|PID-5.3 Patient Name - Additional Names|If present, a newly randomized girl name, if PID-8 Administered Sex is F, otherwise it is given a newly randomized boy name, appended with 'AIRA'|
|PID-6.1 Mother's Maiden Name - Family Name|If present, a newly randomized last name, usually a US county name, appended with 'AIRA' |
|PID-6.2 Mother's Maiden Name - Given Name|If present, a newly randomized girls name, appended with 'AIRA'|
|PID-11 Patient Address|A newly randomized patient address, not a valid mailable address, but city, state and zip are correct. |
|PID-13 Phone Number - Home|Any phone or email listed in repeats will be replaced with a newly randomized phone or email|
|PD1-13 Protection Indicator Effective Date|The date is moved forward in time the same nubmer of days as the message date|
|PD1-13 Immunization Registry Effective Date|The date is moved forward in time the same nubmer of days as the message date|
|PD1-13 Publicity Code Effective Date|The date is moved forward in time the same nubmer of days as the message date|
|NK1-2 Name|If relationship is `MTH`, `GRD`, ``, or `FTH` and if present, last, first and middle names are updated with randonly selected mothers or fathers name, appendeded with AIRA. |
|NK1-4 address|If present the address is replaced with the same address as was randomly generated for the patient. |
|ORC-2 Placer Order Number|If present, the value is replaced with `A` + newly generated MRN in PID-3 + the ORC count to this position in the message|
|ORC-3 Filler Order Number|If present, the value is replaced with `B` + newly generated MRN in PID-3 + the ORC count to this position in the message||||
|RXA-3 Date/Time Start of Administration|If present the date is moved forward in time the same nubmer of days as the message date|
|RXA-3 Date/Time Start End of Administration|If present the date is moved forward in time the same nubmer of days as the message date|
|RXA-16 Substance Expiration Date|If present the date is moved forward in time the same nubmer of days as the message date|
|OBX-14 Date/Time of Observation|If present the date is moved forward in time the same nubmer of days as the message date|
|OBX-5 Observation Value where OBX-3 = `29769-7`|If present the date is moved forward in time the same nubmer of days as the message date|


## Date of Birth Day Shift

`run procedure DATE_OF_BIRTH_DAY_SHIFT`

This will shift the date back by one day. If the day is the 1st of the month it will shift back to the 28th of the previous month. Recommended to run **Date of Birth Rectify** first to ensure the date is not close to the beginning of the month. 

Examples:

|Input|Output|
|-----|------|
|20220105|20220104|
|20220201|20220128|
|20220202|20220201|


## Date of Birth Month Day Swap

`run procedure DATE_OF_BIRTH_MONTH_DAY_SWAP`

We want to see if IIS can pick up on accidental date swaps, such as reporting Jan 5 instead of May 1. 

The challenge with this measure is that for a given random date there is only a 12/30.5 chance that the day will be between the 1st and 12th of the month. Any higher day can't be swapped without creating an invalid date, which we would expect IIS to not accept and most systems to never send. So the solution is that if the first time this argument is run the day is greater than 12 then the date will be shifted backwards in time until it lines up with a day in the 1-12 range. This seems to be an acceptable solution as making a patient a bit older is not usually a problem. The farthest that can be moved back is almost 3 months. A 31st date will be moved backwards two months and placed on the 7th day of the month. (E.g. 03/31/2022 would be moved back to 01/07/2022)

However, if the date is within 1-12 days then it will flip the month and day. Warning, this could put the birth date into the future. Would recommend using patients that are at least a year old and have at least a year until the first vaccination was given, in order to give space for the swap to happen without breaking import rules. 

If you think it would be helpful, I could also change the logic to look to see if the date would be in the future (in either swap position) and then move back the date so that in it's current state, or in it's flipped state it will always be in the present. This would mean that even after moving the date back 3 months, I may need to move it back even further if the current form, or the form I would flip it to in a second step would make a future date. Please tell me if you want me to take this extra step or if you would rather solve this with just making sure the test case is setup properly.

Here are some examples:

|Input|Output|
|-----|------|
|20220105|20220501|
|20220215|20220103|
|20220230|20211206|
|2022023|2022023|
|BAD|BAD|
|20220105104530|20220501|

## Date of Birth Month Shift

`run procedure DATE_OF_BIRTH_MONTH_SHIFT`

This will shift the day back by one month. If the day is on the 29th, 30th, or 31st of month then it will be shifted back to the 28th to ensure there are no conflicts with calendar math. Recommend calling **Date of Birth Rectify** first to ensure date is not on the end of the end of the month.

Examples:

|Input|Output|
|-----|------|
|20220105|20211205|
|20220201|20220101|
|20220531|20220428|


## Date of Birth Rectify

`run procedure DATE_OF_BIRTH_RECTIFY`

This function is needed to shift the dates so that they can be moved around without causing calendar date problems. Execute this first to normalize the dates an ensure there are no dates on the first couple of days of the month or on the last several days of the month. The dates will always shift back, but no more than a a few days. 

Examples:

|Input|Output|
|-----|------|
|20220105|20220105|
|20220201|20220128|
|20220202|20220127|
|20220203|20220203|
|20220228|20220228|
|20220128|20220128|
|20220129|20220126|
|20220130|20220127|
|20220131|20220128|
|20220101|20211228|


## Date of Birth Year Shift

`run procedure DATE_OF_BIRTH_YEAR_SHIFT`

Subtracts one year from the date of birth. If the patient is born on leap day, Feb 29, the date will be moved to Feb 28 in the new year. 

Examples:

|Input|Output|
|-----|------|
|20220105|20210105|
|20000229|19990228|

## Email Add Variation

`run procedure EMAIL_ADD_VARIATION`

[See Add Variation](#add-variation)

## Email Add Alternative Beginnings

`run procedure EMAIL_ALTERNATIVE_BEGINNINGS`

[See Alternative Beginnings](#alternative-beginnings)

## Email Alternative Endings

`run procedure EMAIL_ALTERNATIVE_ENDINGS`

[See Alternative Endings](#alternative-endings)

## Email Alternative Ending Vowels

`run procedure EMAIL_ALTERNATIVE_ENDING_VOWELS`

[See Alternative Ending Vowels](#alternative-ending-vowels)

## Email Alternative Vowels

`run procedure EMAIL_ALTERNATIVE_VOWELS`

[See Alternative Vowels](#alternative-vowels)

## Email Change

`run procedure EMAIL_CHANGE`

Replaces email with a newly generated email. Same as Email Typo, it only acts on emailsthat are already present in the message in PID-13. If there is no value then no email will be generated. An email is any value in PID-13.4 that has an `@` sign. 

## Email Hyphenate Variation

`run procedure EMAIL_HYPHENATE_VARIATION`

Will append a hyphen and random lowercase last name before the `@` in the email address.

|Input|Output|
|-----|------|
|bob@gmail.com|bob-jones@gmail.com|

## Email Repeated Consonants

`run procedure EMAIL_REPEATED_CONSONANTS`

This duplicates consonants that are found in the email address. This will do nothing if the address has no consonants. The algorithm will duplicate any consonant, but gives preferences 3 times higher to a subset of consonants that are probably more often found doubled in names. 

Examples:

|Input|Output|
|-----|------|
|bob@gmail.com|bobb@gmail.com|

## Email Typo

`run procedure EMAIL_TYPO`

Only affects the value in PID-13.4. It will check all repeats and if it sees content that includes a ampersand, it will create a typo. There is no need to specially designate it. Just to be aware, the ampersand could be typoed and if it is running the procedure again will not detect that this is an email address. Thus running this repeatedly might give inconsistent number of typos. 

[See Typo](#typo)

## Email Transpose

`run procedure EMAIL_TRANSPOSE`

[See Transpose Typo](#transpose-typo)

## Email Letter to Number

`run procedure EMAIL_LETTER_TO_NUMBER`

[See Letter to Number Typo](#letter-to-number-typo)

## Email Number to Letter

`run procedure EMAIL_NUMBER_TO_LETTER`

[See Number to Letter Typo](#number-to-letter-typo)

## Email Random Typo

`run procedure EMAIL_RANDOM_TYPO`

[See Random Typo](#random-typo)

## Email Special Characters

`run procedure EMAIL_SPECIAL_CHARACTERS`

[See Special Characters](#special-characters)

## Email Special Characters Extended

`run procedure EMAIL_SPECIAL_CHARACTERS_EXTENDED`

[See Special Characters Extended](#special-characters-extended)

## First Name Add Variation

`run procedure FIRST_NAME_ADD_VARIATION`

[See Add Variation](#add-variation)

## First Name Add Alternative Beginnings

`run procedure FIRST_NAME_ALTERNATIVE_BEGINNINGS`

|Input|Output|
|-----|------|
|Sam|Tsam|
|Liam|Jiam|
|Noah|Moah|
|Oliver|Aliver|
|Elijah|Alijah|
|James|Games|
|William|Villiam|
|Benjamin|Venjamin|
|Lucas|Jucas|
|Henry|Venry|
|Olivia|Alivia|
|Emma|Amma|
|Charlotte|Sarlotte|
|Amelia|Emelia|
|Ava|Eva|
|Sophia|Tsophia|
|Isabella|Esabella|
|Mia|Nia|
|Evelyn|Avelyn|
|Harper|Varper|

[See Alternative Beginnings](#alternative-beginnings)

## First Name Alternative Endings

`run procedure FIRST_NAME_ALTERNATIVE_ENDINGS`

|Input|Output|
|-----|------|
|Sam|Sann|
|Liam|Liann|
|Noah|Noaph|
|Oliver|Oliverrie|
|Elijah|Elijaph|
|James|Jamesz|
|William|Williann|
|Benjamin|Benjamimm|
|Lucas|Lucasz|
|Henry|Henrie|
|Olivia|Oliviay|
|Emma|Emmay|
|Charlotte|Charlottee|
|Amelia|Ameliay|
|Ava|Avay|
|Sophia|Sophiay|
|Isabella|Isabellay|
|Mia|Miay|
|Evelyn|Evelymm|
|Harper|Harperrie|

[See Alternative Endings](#alternative-endings)

## First Name Alternative Ending Vowels

`run procedure FIRST_NAME_ALTERNATIVE_ENDING_VOWELS`

[See Alternative Ending Vowels](#alternative-ending-vowels)

## First Name Alternative Spellings

`run procedure FIRST_NAME_ALTERNATIVE_SPELLINGS`

If the first name passed in does not have an eligible alternative spelling, it will change to a first name that does have one. The algorithm attempts to preserve the gender of the name, but cannot guarantee that.

[See Alternative Spellings](#alternative-spellings)

## First Name Alternative Vowels

`run procedure FIRST_NAME_ALTERNATIVE_VOWELS`

[See Alternative Vowels](#alternative-vowels)

## First Name Change

`run procedure FIRST_NAME_CHANGE`

Changes the first name to a random boy or girl name. Thet name will be replaced without inspection.

Example:

|Input|Output|
|-----|------|
|Robert|Sally|
|Susan|Theresa|
|Cindy|George|

## First Name Convert to Nickname

`run procedure FIRST_NAME_CONVERT_TO_NICKNAME`


Will cycle from name to nickname and then back to name, each procedure is called. Here is an example cycle with "Henry":

|Input|Output|
|-----|------|
|Daniel|Dan|
|Dan|Daniel|
|Daniel|Danny|
|Danny|Daniel|
|Daniel|Danny|

As you can see every name can have more than one nickname. Here is a more complicated example:

|Input|Output|
|-----|------|
|Alexander|Alex|
|Alex|Alexandra|
|Alexandra|Lexi|
|Lexi|Alexandra|
|Alexandra|Alex|
|Alex|Alejandro|
|Alejandro|Alex|
|Alex|Alexander|
|Alexander|Xander|
|Xander|Alexander|

In this example the nicknames also map back to more than one possible name. So this can cycle between different names and nicknames.

If the starting name does not have a nickname then it is replaced with a new name that will have a nickname. Here is an example starting at "Hello":

|Input|Output|
|-----|------|
|Hello|Charlie|
|Charlie|Charles|
|Charles|Chuck|
|Chuck|Charles|
|Charles|Charlie|
|Charlie|Carlos|
|Carlos|Carlitos|

The nickname list was generated by ChatGPT and curated slightly. If we find a list of additional nicknames to add, I'll be happy to add them. The current list has 220 names mapping to 373 nicknames, for a total of 436 unique links. 

The last function is that the case of the name will match what is entered in. The names are mixed case by default, but if the input is all-caps or all-lower case then it will keep that. 

Example:

|Input|Output|
|-----|------|
|monique|mo|
|MONIQUE|MO|
|JASMINE|JAZZY|
|jazzy|jasmine|

## First Name Hyphenate Variation

`run procedure FIRST_NAME_HYPHENATE_VARIATION`

Will cycle a first name that has a dash to separate two names to a space separating the same two names and vice-versa. If there are not two names then a new first name will be appended separated by a dash. Case is preserved if all upper or lower case, otherwise the first letters of each name are capitalized. 

|Input|Output|
|-----|------|
|Amelia-Rose|Amelia Rose|
|Lily May|Lily-May|
|Ruby|Ruby-Jo|

## First Name Remove AIRA Suffix

`run procedure FIRST_NAME_REMOVE_AIRA_SUFFIX`

If the first name ends with `AIRA` then the name is updated to be the same but without the AIRA suffix.

## First Name Repeated Consonants

`run procedure FIRST_NAME_REPEATED_CONSONANTS`

This duplicates consonants that are found in the name. This will do nothing if the name has no consonants. The algorithm will duplicate any consonant, but gives preferences 3 times higher to a subset of consonants that are probably more often found doubled in names. 

Examples:

|Input|Output|
|-----|------|
|Sammie|Sammmie|
|Sam|Samm|
|Kalyn|Kalyyn|
|Howard|Howardd|
|Heather|Heatherr|
|Ivan|Ivvan|

## First Name Typo

`run procedure FIRST_NAME_TYPO`

[See Typo](#typo)

## First Name Transpose

`run procedure FIRST_NAME_TRANSPOSE`

[See Transpose Typo](#transpose-typo)

## First Name Letter to Number

`run procedure FIRST_NAME_LETTER_TO_NUMBER`

[See Letter to Number Typo](#letter-to-number-typo)

## First Name Number to Letter

`run procedure FIRST_NAME_NUMBER_TO_LETTER`

[See Number to Letter Typo](#number-to-letter-typo)

## First Name Random Typo

`run procedure FIRST_NAME_RANDOM_TYPO`

[See Random Typo](#random-typo)

## First Name Special Characters

`run procedure FIRST_NAME_SPECIAL_CHARACTERS`

[See Special Characters](#special-characters)

## First Name Special Characters Extended

`run procedure FIRST_NAME_SPECIAL_CHARACTERS_EXTENDED`

[See Special Characters Extended](#special-characters-extended)

## Last Name Change

`run procedure LAST_NAME_CHANGE`

Changes the last name to a random last name. Thet name will be replaced without inspection.

Example:

|Input|Output|
|-----|------|
|Washington|Gladwin|
|Monroe|Crook|
|Jefferson|McClain|

## Last Name Hyphenate or Swap

`run procedure LAST_NAME_HYPHENATE_OR_SWAP`

Will reverse names that have a dash. If there is no dash then the a random last name is appended with a dash separating. If in mixed case the beginning letter of each name will always be capitalized. Otherwise it will keep lower or upper case. 

|Input|Output|
|-----|------|
|Smith-Jones|Jones-Smith|
|Smith-jones|Jones-Smith|
|smith-jones|jones-smith|
|Smith|Smith-Hougen|
|JONES|JONES-SPONLAND|
|carpenter|carpenter-lueatos|

## Last Name Hyphenate Variation

`run procedure LAST_NAME_HYPHENATE_VARIATION`

Will cycle a last name that has a dash to separate two names to a space separating the same two names and vice-versa. If there are not two names then a new last name will be appended separated by a dash. Case is preserved if all upper or lower case, otherwise the first letters of each name are capitalized. 

|Input|Output|
|-----|------|
|Smith-Jones|Smith Jones|
|Smith Jones|Smith-Jones|
|Smith-jones|Smith Jones|
|smith-jones|smith jones|
|Smith-Jones|Smith Jones|
|Smith Jones|Smith-Jones|
|Smith|Smith-Klickitat|
|JONES|JONES-MAGRI|
|carpenter|carpenter-mclean}

## Last Name Prefix Variation

`run procedure LAST_NAME_PREFIX_VARIATION`

or

`run procedure MOTHERS_MAIDEN_NAME_PREFIX_VARIATION`

Will cycle a name through two versions of a last name with a set of fairly common prefixes. Prefixes may be just prepended to a name (e.g. 'McDonald'), but in other cases may include a space (e.g. 'Mc Donald'). If the name does not have a recognized prefix then a prefix will be added. If the name is only a prefix (e.g. 'Mc') then a random name will be added. That way you can pick a standard prefix and get a random name every time. 

Examples:

|Input|Output|
|-----|------|
|Smith|De La Smith|
|Von|Von Parasari|
|Von Washington|VonWashington|
|VonWashington|Von Washington|
|De La Washington|DeLaWashington|
|DeLaWashington|De La Washington|
|smith|de la smith|
|SMITH|BEN SMITH|

These are the prefixes that are recognized:
* Ab
* Abu
* Af
* Al
* Ap
* Bar
* Ben
* Bet
* Da
* De
* De La
* Del
* Della
* Der
* Di
* Dos
* Du
* Du
* El
* La
* Le
* Mac
* Mc
* Mck
* Mhic
* Mic
* Ter
* Van
* Van De
* Van Den
* Van Der
* Ven Het
* Von

## Remove Last Name Prefix

`run procedure REMOVE_LAST_NAME_PREFIX`

or

`run procedure REMOVE_MOTHERS_MAIDEN_NAME_PREFIX`

This procedure can reverse the above procedure (Last Name Prefix Variation). If a last name starts with any of the prefixes in the list above, it will remove it leaving the rest of the last name as is. If the last name consists of only the prefix, it will replace the last name with a random last name.

|Input|Output|
|-----|------|
|Von Smith|Smith|
|VonSmith|Smith|
|De La Washington|Washington|
|McDonald|Donald|
|Mcdonald|Donald|
|vonsmith|smith|
|VON SMITH|SMITH|
|Von|Lincoln|
|Von|Fillmore|
|Von|Jackson|

## Last Name Remove AIRA Suffix

`run procedure LAST_NAME_REMOVE_AIRA_SUFFIX`

If the last name ends with `AIRA` then the name is updated to be the same but without the AIRA suffix.

## Last Name Typo

`run procedure LAST_NAME_TYPO`

[See Typo](#typo)

## Last Name Transpose

`run procedure LAST_NAME_TRANSPOSE`

[See Transpose Typo](#transpose-typo)

## Last Name Letter to Number

`run procedure LAST_NAME_LETTER_TO_NUMBER`

[See Letter to Number Typo](#letter-to-number-typo)

## Last Name Number to Letter

`run procedure LAST_NAME_NUMBER_TO_LETTER`

[See Number to Letter Typo](#number-to-letter-typo)

## Last Name Random Typo

`run procedure LAST_NAME_RANDOM_TYPO`

[See Random Typo](#random-typo)

## Last Name Add Alternative Beginnings

`run procedure LAST_NAME_ALTERNATIVE_BEGINNINGS`

|Input|Output|
|-----|------|
|Christopher|Kristopher|
|Spletzer|Pletzer|
|Squib|Quib|
|Thraselton|Fraselton|
|Bland|Land|
|Brown|Rown|
|Fleckner|Leckner|
|Fraselton|Thaselton|
|Klaus|Laus|
|Proud|Roud|
|Schrute|Chrute|
|Skellig|Cellig|
|Spratt|Pratt|
|Stclair|Tclair|
|Swartzman|Wartzman|
|Thaselton|Faselton|
|Twanbly|Wanbly|

[See Alternative Beginnings](#alternative-beginnings)

## Last Name Alternative Endings

`run procedure LAST_NAME_ALTERNATIVE_ENDINGS`

|Input|Output|
|-----|------|
|Brick|Brikee|
|Benedict|Beneditus|
|Swift|Swiftee|
|Fairchild|Fairchilder|
|Gandalf|Gandalfie|
|Phelp|Phelpy|

[See Alternative Endings](#alternative-endings)

## Last Name Alternative Ending Vowels

`run procedure LAST_NAME_ALTERNATIVE_ENDING_VOWELS`

[See Alternative Ending Vowels](#alternative-ending-vowels)

## Last Name Repeated Consonants

`run procedure LAST_NAME_REPEATED_CONSONANTS`

This duplicates consonants that are found in the name. This will do nothing if the name has no consonants. The algorithm will duplicate any consonant, but gives preferences 3 times higher to a subset of consonants that are probably more often found doubled in names. 

Examples:

|Input|Output|
|-----|------|
|Sanchez|Sancchez|
|Yates|Yattes|
|Wiggins|Wigggins|
|Vasquez|Vasqquez|
|Lambert|Lamberrt|
|Daugherty|Dauggherty|

## Last Name Alternative Spellings

`run procedure LAST_NAME_ALTERNATIVE_SPELLINGS`

[See Alternative Spellings](#alternative-spellings)

## Last Name Alternative Vowels

`run procedure LAST_NAME_ALTERNATIVE_VOWELS`

[See Alternative Vowels](#alternative-vowels)

## Last Name Add Variation

`run procedure LAST_NAME_ADD_VARIATION`

[See Add Variation](#add-variation)

## Last Name Special Characters

`run procedure LAST_NAME_SPECIAL_CHARACTERS`

[See Special Characters](#special-characters)

## Last Name Special Characters Extended

`run procedure LAST_NAME_SPECIAL_CHARACTERS_EXTENDED`

[See Special Characters Extended](#special-characters-extended)

## Middle Name Change

`run procedure MIDDLE_NAME_CHANGE`

Changes the middle name to a random boy or girl name. Thet name will be replaced without inspection.

Example:

|Input|Output|
|-----|------|
|Robert|Sally|
|Susan|Theresa|
|Cindy|George|

## Middle Name Hyphenate Variation

`run procedure MIDDLE_NAME_HYPHENATE_VARIATION`

Will cycle a middle name that has a dash to separate two names to a space separating the same two names and vice-versa. If there are not two names then a new middle name will be appended separated by a dash. Case is preserved if all upper or lower case, otherwise the first letters of each name are capitalized. 

|Input|Output|
|-----|------|
|Amelia-Rose|Amelia Rose|
|Lily May|Lily-May|
|Ruby|Ruby-Jo|

## Middle Name In First Name Variation

`run procedure MIDDLE_NAME_IN_FIRST_NAME_VARIATION`

Simply moves the name from the middle name position to the first name position, concatenated behind the name. Unless the middle name is empty, then it tries to find the second name behind the first and moves that to the middle name. If there is no first name, or the middle name is missing and the first name does not have an extra name, then no change is made. This function is not safe for use on real data. If the first name contains three or more names, it assumes the first name is the first name, and the rest are part of the middle name. Thus "Mary Ann" will be split. 

Examples:

|Input|Output|
|-----|------|
|Sam, Liam|Sam Liam, |
|Sam Liam, |Sam, Liam|
|SamLiam, |SamLiam, |
|Sam, |Sam, |
|, Liam|, Liam|
|Mary Ann Sue, |Mary, Ann Sue|

## Middle Name Typo

`run procedure MIDDLE_NAME_TYPO`

[See Typo](#typo)

## Middle Name Transpose

`run procedure MIDDLE_NAME_TRANSPOSE`

[See Transpose Typo](#transpose-typo)

## Middle Name Letter to Number

`run procedure MIDDLE_NAME_LETTER_TO_NUMBER`

[See Letter to Number Typo](#letter-to-number-typo)

## Middle Name Number to Letter

`run procedure MIDDLE_NAME_NUMBER_TO_LETTER`

[See Number to Letter Typo](#number-to-letter-typo)

## Middle Name Random Typo

`run procedure MIDDLE_NAME_RANDOM_TYPO`

[See Random Typo](#random-typo)

## Middle Name Add Alternative Beginnings

`run procedure MIDDLE_NAME_ALTERNATIVE_BEGINNINGS`

|Input|Output|
|-----|------|
|Clark|Klark|
|Crow|Krow|
|Drake|Trake|
|Dwight|Twight|
|Glass|Lass|
|Grass|Gass|
|Krow|Chrow|
|Plaza|Laza|
|Shane|Thane|
|Slackford|Lackford|
|Snore|Nore|
|Stratford|Tatford|
|Trill|Rill|
|Wrtrykowski|Rtrykowski|
|Quinn|Kinn|

[See Alternative Beginnings](#alternative-beginnings)

## Middle Name Alternative Endings

`run procedure MIDDLE_NAME_ALTERNATIVE_ENDINGS`

|Input|Output|
|-----|------|
|Kemp|Kempie|
|Armond|Armody|
|Hank|Haky|
|Belmont|Belmotie|
|Egypt|Egyptie|
|Claiborn|Claiborny|
|Edelgard|Edelgardy|

[See Alternative Endings](#alternative-endings)

## Middle Name Alternative Ending Vowels

`run procedure MIDDLE_NAME_ALTERNATIVE_ENDING_VOWELS`

[See Alternative Ending Vowels](#alternative-ending-vowels)

## Middle Name Repeated Consonants

`run procedure MIDDLE_NAME_REPEATED_CONSONANTS`

This duplicates consonants that are found in the name. This will do nothing if the name has no consonants. The algorithm will duplicate any consonant, but gives preferences 3 times higher to a subset of consonants that are probably more often found doubled in names. 

Examples:

|Input|Output|
|-----|------|
|Bradley|Brradley|
|Blankenship|Blankenshipp|
|Mccarty|Mccartty|
|Barrett|Barrettt|
|Matthews|Matthewws|
|Wyatt|Wyattt|

## Middle Name Alternative Spellings

`run procedure MIDDLE_NAME_ALTERNATIVE_SPELLINGS`

If the middle name passed in does not have an eligible alternative spelling, it will change to a middle name that does have one. The algorithm attempts to preserve the gender of the name, but cannot guarantee that.

[See Alternative Spellings](#alternative-spellings)

## Middle Name Alternative Vowels

`run procedure MIDDLE_NAME_ALTERNATIVE_VOWELS`

[See Alternative Vowels](#alternative-vowels)

## Middle Name Add Variation

`run procedure MIDDLE_NAME_ADD_VARIATION`

[See Add Variation](#add-variation)

## Middle Name Special Characters

`run procedure MIDDLE_NAME_SPECIAL_CHARACTERS`

[See Special Characters](#special-characters)

## Middle Name Special Characters Extended

`run procedure MIDDLE_NAME_SPECIAL_CHARACTERS_EXTENDED`

[See Special Characters Extended](#special-characters-extended)

## Mother's First Name Add Variation

`run procedure MOTHERS_FIRST_NAME_ADD_VARIATION`

[See Add Variation](#add-variation)

## Mother's First Name Add Alternative Beginnings

`run procedure MOTHERS_FIRST_NAME_ALTERNATIVE_BEGINNINGS`

[See Alternative Beginnings](#alternative-beginnings)

## Mother's First Name Alternative Endings

`run procedure MOTHERS_FIRST_NAME_ALTERNATIVE_ENDINGS`

[See Alternative Endings](#alternative-endings)

## Mother's First Name Alternative Ending Vowels

`run procedure MOTHERS_FIRST_NAME_ALTERNATIVE_ENDING_VOWELS`

[See Alternative Ending Vowels](#alternative-ending-vowels)

## Mother's First Name Alternative Spellings

`run procedure MOTHERS_FIRST_NAME_ALTERNATIVE_SPELLINGS`

Will only use the eligible girl's name list if the name passed in is not eliglble.

[See Alternative Spellings](#alternative-spellings)

## Mother's First Name Alternative Vowels

`run procedure MOTHERS_FIRST_NAME_ALTERNATIVE_VOWELS`

[See Alternative Vowels](#alternative-vowels)

## Mother's First Name Change

`run procedure MOTHERS_FIRST_NAME_CHANGE`

Changes the mother's first name to a random girl name. Thet name will be replaced without inspection.

Example:

|Input|Output|
|-----|------|
|Susan|Theresa|
|Cindy|Sally|

## Mother's First Name Hyphenate Variation

`run procedure MOTHERS_FIRST_NAME_HYPHENATE_VARIATION`

Will cycle a mother's first name that has a dash to separate two names to a space separating the same two names and vice-versa. If there are not two names then a new first name will be appended separated by a dash. Case is preserved if all upper or lower case, otherwise the first letters of each name are capitalized. 

|Input|Output|
|-----|------|
|Amelia-Rose|Amelia Rose|
|Lily May|Lily-May|
|Ruby|Ruby-Jo|

## Mother's First Name Repeated Consonants

`run procedure MOTHERS_FIRST_NAME_REPEATED_CONSONANTS`

This duplicates consonants that are found in the name. This will do nothing if the name has no consonants. The algorithm will duplicate any consonant, but gives preferences 3 times higher to a subset of consonants that are probably more often found doubled in names. 

Examples:

|Input|Output|
|-----|------|
|Sammie|Sammmie|
|Kalyn|Kalyyn|
|Heather|Heatherr|

## Mother's First Name Typo

`run procedure MOTHERS_FIRST_NAME_TYPO`

[See Typo](#typo)

## Mother's First Name Transpose

`run procedure MOTHERS_FIRST_NAME_TRANSPOSE`

[See Transpose Typo](#transpose-typo)

## Mother's First Name Letter to Number

`run procedure MOTHERS_FIRST_NAME_LETTER_TO_NUMBER`

[See Letter to Number Typo](#letter-to-number-typo)

## Mother's First Name Number to Letter

`run procedure MOTHERS_FIRST_NAME_NUMBER_TO_LETTER`

[See Number to Letter Typo](#number-to-letter-typo)

## Mother's First Name Random Typo

`run procedure MOTHERS_FIRST_NAME_RANDOM_TYPO`

[See Random Typo](#random-typo)

## Mother's First Name Special Characters

`run procedure MOTHERS_FIRST_NAME_SPECIAL_CHARACTERS`

[See Special Characters](#special-characters)

## Mother's First Name Special Characters Extended

`run procedure MOTHERS_FIRST_NAME_SPECIAL_CHARACTERS_EXTENDED`

[See Special Characters Extended](#special-characters-extended)

## Mother's Maiden Name Change

`run procedure MOTHERS_FIRST_NAME_CHANGE`

Changes the mother's maiden name to a random last name. Thet name will be replaced without inspection.

Example:

|Input|Output|
|-----|------|
|Washington|Gladwin|
|Monroe|Crook|
|Jefferson|McClain|

## Mother's Maiden Name Typo

`run procedure MOTHERS_MAIDEN_NAME_TYPO`

[See Typo](#typo)

## Mother's Maiden Name Transpose

`run procedure MOTHERS_MAIDEN_NAME_TRANSPOSE`

[See Transpose Typo](#transpose-typo)

## Mother's Maiden Name Letter to Number

`run procedure MOTHERS_MAIDEN_NAME_LETTER_TO_NUMBER`

[See Letter to Number Typo](#letter-to-number-typo)

## Mother's Maiden Name Number to Letter

`run procedure MOTHERS_MAIDEN_NAME_NUMBER_TO_LETTER`

[See Number to Letter Typo](#number-to-letter-typo)

## Mother's Maiden Name Random Typo

`run procedure MOTHERS_MAIDEN_NAME_RANDOM_TYPO`

[See Random Typo](#random-typo)

## Mother's Maiden Name Add Alternative Beginnings

`run procedure MOTHERS_MAIDEN_NAME_ALTERNATIVE_BEGINNINGS`

|Input|Output|
|-----|------|
|Pastel|Quastel|
|Sanders|Tsanders|
|Xander|Ekander|
|Yennifer|Wennifer|
|Zozo|Sozo|

[See Alternative Beginnings](#alternative-beginnings)

## Mother's Maiden Name Alternative Endings

`run procedure MOTHERS_MAIDEN_NAME_ALTERNATIVE_ENDINGS`

|Input|Output|
|-----|------|
|York|Yorkie|
|Fisk|Fisky|
|Chasm|Chasmon|
|Whisp|Whisper|
|Forrest|Forreon|

[See Alternative Endings](#alternative-endings)

## Mother's Maiden Name Alternative Ending Vowels

`run procedure MOTHERS_MAIDEN_NAME_ALTERNATIVE_ENDING_VOWELS`

[See Alternative Ending Vowels](#alternative-ending-vowels)

## Mother's Maiden Name Hyphenate Variation

`run procedure MOTHERS_MAIDEN_NAME_HYPHENATE_VARIATION`

Will cycle a mother's maiden last name that has a dash to separate two names to a space separating the same two names and vice-versa. If there are not two names then a new last name will be appended separated by a dash. Case is preserved if all upper or lower case, otherwise the first letters of each name are capitalized. 

|Input|Output|
|-----|------|
|Smith-Jones|Smith Jones|
|Smith Jones|Smith-Jones|
|Smith-jones|Smith Jones|
|smith-jones|smith jones|
|Smith-Jones|Smith Jones|
|Smith Jones|Smith-Jones|
|Smith|Smith-Klickitat|
|JONES|JONES-MAGRI|
|carpenter|carpenter-mclean}

## Mother's Maiden Name Repeated Consonants

`run procedure MOTHERS_MAIDEN_NAME_REPEATED_CONSONANTS`

This duplicates consonants that are found in the name. This will do nothing if the name has no consonants. The algorithm will duplicate any consonant, but gives preferences 3 times higher to a subset of consonants that are probably more often found doubled in names. 

Examples:

|Input|Output|
|-----|------|
|Simmons|Simmmons|
|Rasmussen|Rasmussenn|
|Blanchard|Blancharrd|
|Chandler|Chandlerr|
|Carpenter|Carppenter|
|Pitts|Pittss|

## Mother's Maiden Name Remove AIRA Suffix

`run procedure MOTHERS_MAIDEN_NAME_REMOVE_AIRA_SUFFIX`

If the mother's maiden name ends with `AIRA` then the name is updated to be the same but without the AIRA suffix.

## Mother's Maiden Name Alternative Spellings

`run procedure MOTHERS_MAIDEN_NAME_ALTERNATIVE_SPELLINGS`

[See Alternative Spellings](#alternative-spellings)

## Mother's Maiden Name Alternative Vowels

`run procedure MOTHERS_MAIDEN_NAME_ALTERNATIVE_VOWELS`

[See Alternative Vowels](#alternative-vowels)

## Mother's Maiden Name Add Variation

`run procedure MOTHERS_MAIDEN_NAME_ADD_VARIATION`

[See Add Variation](#add-variation)

## Mother's Maiden Name Special Characters

`run procedure MOTHERS_MAIDEN_NAME_SPECIAL_CHARACTERS`

[See Special Characters](#special-characters)

## Mother's Maiden Name Special Characters Extended

`run procedure MOTHERS_MAIDEN_NAME_SPECIAL_CHARACTERS_EXTENDED`

[See Special Characters Extended](#special-characters-extended)

## Phone Change

`run procedure PHONE_CHANGE`

Replaces phone with a newly generated phone or email. Same as the Phone Typo, it only acts on phones that are already present in the message in PID-13. If there is no value then no phone will be generated. A phone is considered to be any value in PID-13.7 that is more than 3 characters long.

## Phone Typo

`run procedure PHONE_TYPO`

Only affects the value in PID-13.7. It will check all repeats and if it sees content longer at least 4 characters long it will create a typo in it. It does not check any other value in PID-13, and does not depend on designating this as a phone number. The area code is not affected. 

[See Typo](#typo)

## Phone Transpose

`run procedure PHONE_TRANSPOSE`

[See Transpose Typo](#transpose-typo)

## Phone Letter to Number

`run procedure PHONE_LETTER_TO_NUMBER`

[See Letter to Number Typo](#letter-to-number-typo)

## Phone Number to Letter

`run procedure PHONE_NUMBER_TO_LETTER`

[See Number to Letter Typo](#number-to-letter-typo)

## Phone Random Typo

`run procedure PHONE_RANDOM_TYPO`

[See Random Typo](#random-typo)

## Remove Vaccination Groups

`run procedure REMOVE_VACCINATION_GROUPS where [Field Ref] equals '[Value]'`

This is a general purpose procedure to remove all segments associated with a specific vaccination criteria that meet a specific condition. This was originally developed to remove all refused vaccinations from production messages being sent to IIS. When running the message you must specify which field in the segment group to look at and what value it must be. If the value is met then that ORC/RXA/OBX group is removed from the message. 

Example that shows removing all refusals from the message:

`run procedure Remove_Vaccination_Groups where RXA-20 equals 'RE'`



## Suffix Variation

`run procedure SUFFIX_VARIATION`

Alternates a known suffix between the suffix, last name, and first name fields. The suffix must be "Jr", "Junior", "Sr", "Senior", "III", or "II". If the suffix is missing or not recognized in the suffix field, or not found at the end of the last name or first name field then a new suffix is randomly chosen and placed in the suffix field. 

Examples

|Input|Output|
|-----|------|
|Smith, Sam, Jr|Smith Jr, Sam, |
|Smith Jr, Sam, |Smith, Sam Jr, |
|Smith, Sam Jr, |Smith, Sam, Jr|
|Smith, Sam, |Smith, Sam, II|
|Smith, Sam, |Smith, Sam, Jr|
|Smith, Sam, UNKNOWN|Smith, Sam, Jr|

## Suffix Variation Numbers

`run procedure SUFFIX_VARIATION_NUMBERS`

Alternates a known suffix between the suffix, last name, and first name fields. The suffix must be "2nd" or "3rd". If the suffix is missing or not recognized in the suffix field, or not found at the end of the last name or first name field then a new suffix is randomly chosen and placed in the suffix field. 

Examples

|Input|Output|
|-----|------|
|Smith, Sam, 2nd|Smith 2nd, Sam, |
|Smith 2nd, Sam, |Smith, Sam 2nd, |
|Smith, Sam 2nd, |Smith, Sam, 2nd|
|Smith, Sam, |Smith, Sam, 2nd|
|Smith, Sam, |Smith, Sam, 3rd|
|Smith, Sam, UNKNOWN|Smith, Sam, 2nd|

## Suffix Variation Periods

`run procedure SUFFIX_VARIATION_PERIODS`

Alternates a known suffix between the suffix, last name, and first name fields. The suffix must be "Jr." or "Sr.". If the suffix is missing or not recognized in the suffix field, or not found at the end of the last name or first name field then a new suffix is randomly chosen and placed in the suffix field. 

Examples

|Input|Output|
|-----|------|
|Smith, Sam, Jr.|Smith Jr., Sam, |
|Smith Jr., Sam, |Smith, Sam Jr., |
|Smith, Sam Jr., |Smith, Sam, Jr|
|Smith, Sam, |Smith, Sam, Sr.|
|Smith, Sam, |Smith, Sam, Jr.|
|Smith, Sam, UNKNOWN|Smith, Sam, Jr.|

## Typo

Procedures for inducing a typo in user entered fields are all solved with the same logic. A random letter is chosen in the name, any letter after the first one. (The first one is never typoed.) The randomly chosen letter is replaced with a letter that sits next to it on the keyboard.

Examples

|Input|Output|
|-----|------|
|Samuel|Sajuel|
|Emily|Emoly|
|Mary Sue|Magy Sue|
|Ye Sune|Ye Sume|
|CARPENTER|CATPENTER|

There is an interesting article on typing mistakes here: https://datagenetics.com/blog/november42012/index.html I did not end up following this, but want to keep this for future reference in case we want to make further improvements.

## Transpose Typo

Introduces a typo by randomly swapping two characters next to or near each other in the user entered field. The first character will never be swapped, and we don't swap two of the same character (for example `Brooke` will avoid swapping the `o`s to produce the exact same result).

Examples

|Input|Output|
|-----|------|
|Samuel|Saumel|
|Emily|Emiyl|
|Mary Sue|Mayr Sue|
|Ye Sune|Ye Snue|
|CARPENTER|CARPNETER|

## Letter to Number Typo

Introduces a typo by changing a random letter to a "similar" number in the user entered field. The first character will never be swapped.

Examples

|Input|Output|
|-----|------|
|Samuel|S4muel|
|Emily|Em1ly|
|Mary Sue|Mary 5ue|
|Ye Sune|Ye Sun3|
|CARPENTER|CAR0ENTER|

## Number to Letter Typo

Introduces a typo by changing a random number to a "similar" letter in the user entered field. The first character will never be swapped. For most text, no typo will be introduced since there are no numbers.

Examples

|Input|Output|
|-----|------|
|100 Main St.|1o0 Main St.|
|555-123-4567|5S5-123-4567|
|555-123-4567|555-l23-4567|

## Random Typo

Not a unique procedure in and of itself, but a way to randomly apply one of the existing typo procedures against the user entered field. This procedure will randomly order the four existing typo procedures: [Typo](#typo), [Transpose Typo](#transpose-typo), [Letter to Number Typo](#letter-to-number-typo), and [Number to Letter Typo](#number-to-letter-typo), and apply the procedure until the text changes.

Examples

|Input|Output|
|-----|------|
|100 Main St.|100 Mqin St.|
|100 Main St.|100 Mian St.|
|100 Main St.|100 Ma1n St.|
|100 Main St.|1o0 Main St.|

## Alternative Beginnings

Initial letters are very important to matching, but these can either be mistyped, misheard, or have common substitutes. This looks at the initial consonant or consonant cluster and replaces with something that seems close (either phonetically or on the keyboard.) I pulled a list of known English consonants from here: https://ab51.org/?page_id=10178 Some of the substitutions are not very strong, but every letter has to have a substitution so that we can ensure that all names put through this procedure will now start with a different letter.

This is the list of substitutions, the top ones are tried first and the rest in order. This ensures the three digit, then two digit match before trying to match the single digits. 

|Consonant|Substitution|
|-----|------|
|chr|kr|
|spl|pl|
|squ|qu|
|thr|fr|
|str|t|
|bl|l|
|br|r|
|ch|s|
|cl|kl|
|cr|kr|
|dr|tr|
|dw|tw|
|fl|l|
|fr|th|
|gl|l|
|gr|g|
|kl|l|
|kr|chr|
|pl|l|
|pr|r|
|sc|c|
|sh|th|
|sk|c|
|sl|l|
|sn|n|
|sp|p|
|st|t|
|sw|w|
|th|f|
|tr|r|
|tw|w|
|wr|r|
|qu|k|
|a|e|
|b|v|
|c|k|
|d|th|
|e|a|
|f|b|
|g|k|
|h|v|
|i|e|
|j|g|
|k|c|
|l|j|
|m|n|
|n|m|
|o|a|
|p|qu|
|q|p|
|r|h|
|s|ts|
|t|l|
|u|y|
|v|w|
|w|v|
|x|ek|
|y|w|
|z|s|

## Alternative Endings

The trailing letters should not be as important for matching and often have mistakes in them. This tries to replicate some of the common substitutions but always guarantees that the ending is changed to something else. Common cluster final sounds were taken from here: https://ab51.org/?page_id=10178

Here are the substitutions. They are tried in descending order until a match is found:

|Ending|Replacement|
|-----|------|
|ck|kee|
|ct|tus|
|ft|ftee|
|ld|lder|
|lf|lfie|
|lp|lpy|
|lt|ltie|
|mp|mpie|
|nd|dy|
|nk|ky|
|nt|tie|
|pt|ptie|
|rn|rny|
|rd|rdy|
|rk|rkie|
|sk|sky|
|sm|smon|
|sp|sper|
|st|on|
|a|ay|
|b|bbie|
|c|k|
|d|dd|
|e|ee|
|f|ffy|
|g|ggy|
|h|ph|
|i|ie|
|j|ch|
|k|ck|
|l|ls|
|m|nn|
|n|mm|
|o|oo|
|p|ppy|
|q|que|
|r|rrie|
|s|sz|
|t|ts|
|u|oo|
|v|f|
|w|o|
|x|cks|
|y|ie|
|z|ss|

## Alternative Ending Vowels

Trailing vowels and vowel sounds are swapped around with like-sounding letters. If the input doesn't end with any of the matching letter combinations, it picks a brand new name from a set of lists that does end with a vowel sound. This guarantees that the input will change, either swapping trailing vowels or a new name with eligible trailing vowels.

Here are the groups of letters that will be tested for and exchanged. The swap will stay within the same group, so a `y` can swap to an `ie`, but a `y` will not be replaced with an `ew`.

|Groups|
|-----|
|"ie", "y", "ey", "ee", "i"|
|"o", "oe", "oh", "ow"|
|"u", "ew", "ue", "eau", "ou", "ieu", "iew"|
|"a", "ah", "uh"|

## Alternative Spellings

Proper names can be swapped out for a name with an alternative spelling, for example `Sarah` to `Sara`, or vice-versa. If a name is provided that doesn't have an alternative spelling, such as `Brad`, a name that does have an alternative spelling will be swapped in, for example `Zach` (`Zack`). Some names have more than one alternative spelling, in that case the swap is randomly selected from that group.

A different name is always guaranteed, whether it's swapping between two names, picking among a small group of similar names, or switching from an ineligible name to a name that does have an alternative spelling.

Here are a few example swaps:

|Input|Output|
|-----|------|
|Steven|Stephen|
|Stephen|Steven|
|Kurt|Curt|
|Aria|Arya|
|Zackary|Zachary|
|Zackary|Zackery|
|Zackary|Zachery|
|Smith|Smyth|

## Alternative Vowels

The algorithm randomly selects a vowel or vowel combination and tries to substitute with another randomly selected vowel that is considered be similar to it in pronunciation in at least some English words. It has no context, so often the substitution will make little sense in it's position. But it seems to make sensible replacements, that many are possible, if not all of them likely. This algorithm does not guarantee to find a substitution. It will not work if there are no vowels or no vowels passed the first position. If the name begins with a vowel then no substitution is made. If a substitution can not be randomly found in 100 tries, then the name is not changed, but rather left as is. 

Here are the groups of vowels that are considered to be self-replaceable:

* a, ai, ay, ei, ey, ea
* ar, ai
* e, ee, ea, ie, ei
* e, ea
* er, ur, ir, or, ear, ar
* i, y
* i, ie, y, uy
* o, oa, ow
* oi, oy
* oo, u, ou
* ou, ow
* ow, aw, au
* u, ew, eu, ue, ui
* ouu, o, oo, ew, ue, ui, ou

Here are example outputs:

|Input|Output|
|-----|------|
|Sammie|Sammiea|
|Sammie|Sammye|
|Sammie|Sammei|
|Sammie|Sammi|
|Sammie|Sammiea|
|Herbert|Hearbert|
|Herbert|Hearbert|
|Herbert|Hearbert|
|Herbert|Hearbert|
|Greyson|Greison|
|Greyson|Greayson|
|Greyson|Greayson|
|Greyson|Greayson|
|Greyson|Greysoan|
|Emily|Emyly|
|Emily|Emili|
|Emily|Emyly|
|Emily|Emyly|
|Emily|Emili|
|Emily|Emyly|
|Earl|Eail|
|Earl|Eail|
|Earl|Eearl
|Earl|Eorl|
|Earl|Eairl|
|Annie|Annye|
|Annie|Anne|
|Annie|Annye|
|Annie|Anniea|
|Ann|Ann|
|Ann|Ann|
|Ann|Ann|
|Ann|Ann|
|Ann|Ann|

## Add Variation

The name will be varied by shifting between two possible states:

* Name without an apostrophe or space is replaced with a word with either an apostrophe or space appearing before the first capitalized letter after the first letter in a mixed-cased word or after the first group of vowels. 
* Name with an apostrophe or space will be contracted back to a mixed-case name. The apostrophe takes precedence over the space, and only one of them is contracted. 

There are edge cases where a name will not be transformed, for names that are too short or do not have vowels. 

Here are some example transitions. 

|Input|Output|
|-----|------|
|De'Shawn|DeShawn|
|De Shawn|DeShawn|
|DeShawn|De'Shawn|
|Deshawn|De'Shawn|
|DesHawn|Des'Hawn|
|DESHAWN|DE'SHAWN|
|Anne|A Nne|
|May|Ma'Y|
|Bee|Bee|
|Neelima|Nee Lima|
|Be e|BeE|
|Peter|Pe'Ter|
|O'Henry|OHenry|
|O Henry|OHenry|
|OHenry|O'Henry|
|Deuteaux|Deu'Teaux|
|'DeShawn|'DeShawn|
|DeShawn'|DeShawn'|
|DeShaw'n|DeShawN|
|D'eShawn|DEShawn|

## Special Characters

This procedure attempts to swap a single eligible character with a similar looking diacritic character. It will never change the first character. A swap is guaranteed if at least one of the eligible characters is in the user input (outside the first character). The procedure does not swap back from diacritic to non-diacritic character.

Here are the eligible characters and their possible exchanges:

| Eligible | Swaps   |
|----------|---------|
| a        | á       |
| e        | é       |
| i        | í       |
| n        | ñ       |
| o        | ó       |
| u        | ú, ü    |

And some exmaple input/outputs:

|Input|Output|
|-----|------|
|Amy|Amy|
|Derek|Dérek|
|Derek|Derék|
|Louie|Lóuie|
|Louie|Loúie|
|Louie|Loüie|
|Louie|Louíe|
|Louie|Louíé|

## Special Characters Extended

This procedure attempts to swap a single eligible character with a similar looking diacritic character from a much larger set of both eligible and replacement diacritics. It will never change the first character. A swap is guaranteed if at least one of the eligible characters is in the user input (outside the first character). The procedure does not swap back from diacritic to non-diacritic character.

Here are the eligible characters and their possible exchanges:

| Eligible | Swaps                             |
| -------- | --------------------------------- |
| a        | ā, â, ä, á, à, ą, å, ǟ, æ, ă, ạ, ã, ả, ấ, ắ, ặ |
| c        | č, ç, ć, ĉ                       |
| d        | ḑ, đ, ď                         |
| e        | ē, ê, ë, é, è, ę, ė, ě, ё, ề       |
| g        | ģ, ğ, ĝ                          |
| h        | ĥ                                |
| i        | ī, î, ï, í, ì, į                   |
| j        | ĵ                                |
| k        | ķ, ќ                            |
| l        | ļ, ł, ĺ                          |
| n        | ņ, ñ, ŉ, ň, ń                    |
| o        | ô, ö, ó, ò, õ, ő, ō, ȯ, ȱ, ȭ, ø, ơ, ỏ |
| r        | ŗ, ř, ŕ, ґ                      |
| s        | š, ś, ş, ș, ŝ                    |
| t        | ț, ť                            |
| u        | ū, û, ü, ú, ù, ų, ū, ű, ŭ, ư       |
| w        | ŵ, ẅ, ẃ, ẁ                    |
| y        | ŷ, ÿ, ý, ỳ, ў                   |
| z        | ž, ź, ż                          |

And some exmaple input/outputs:

| Input    | Output   |
| -------- | -------- |
| Derek    | Dérek    |
| Louie    | Louïe    |
| Benjamin | Bénjamin |
| Sophia   | Sǒphia   |
| Ethan    | Eťhan    |
| Mason    | Mǎson    |
| Jacob    | Jǒcob    |
| William  | Wílliam  |
| Harper   | Hárper   |
| Mia      | Mía      |
| Michael  | Mïchael  |
| Daniel   | Dániel   |
| Charlotte| Chǎrlotte|
| Matthew  | Mǎtthew  |