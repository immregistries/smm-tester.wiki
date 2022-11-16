Messages can be transformed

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




# Procedures

## Add Funding Eligibility To All RXA

ADD_FUNDING_ELGIBILITY_TO_ALL_RXA

## Remove Vaccination Groups

REMOVE_VACCINATION_GROUPS

## ADD_OBX_FOR_FUNDING_ELIGIBILITY_TO_ALL_RXA

## ADD_OBX_FOR_FUNDING_ELIGIBILITY_TO_ALL_ADMINISTERED_RXA

## ADD_OBX_FOR_FUNDING_SOURCE_TO_ALL_RXA

## ADD_OBX_FOR_FUNDING_SOURCE_TO_ALL_ADMINISTERED_RXA

## ANONYMIZE_AND_UPDATE_RECORD

## FIRST_NAME_REMOVE_AIRA_SUFFIX

## LAST_NAME_REMOVE_AIRA_SUFFIX

## FIRST_NAME_CONVERT_TO_NICKNAME

## FIRST_NAME_ADD_VARIATION

## LAST_NAME_HYPHENATE_OR_SWAP

## LAST_NAME_HYPHENATE_VARIATION

## LAST_NAME_PREFIX_VARIATION

## FIRST_NAME_ALTERNATIVE_VOWELS

## FIRST_NAME_REPEATED_CONSONANTS

## FIRST_NAME_ALTERNATIVE_BEGINNINGS

## FIRST_NAME_ALTERNATIVE_ENDINGS

## MIDDLE_NAME_IN_FIRST_NAME_VARIATION

## SUFFIX_VARIATION

## LAST_NAME_TYPO

## FIRST_NAME_TYPO

## ADDRESS_STREET_CHANGE

## ADDRESS_STREET_TYPO

## ADDRESS_CITY_TYPO

## DATE_OF_BIRTH_MONTH_DAY_SWAP

## DATE_OF_BIRTH_RECTIFY

## DATE_OF_BIRTH_MONTH_SHIFT

## DATE_OF_BIRTH_YEAR_SHIFT

## DATE_OF_BIRTH_DAY_SHIFT

## ADMINISTRATIVE_SEX_VARIATION

## EMAIL_CHANGE

## EMAIL_TYPO

## PHONE_CHANGE

## PHONE_TYPO