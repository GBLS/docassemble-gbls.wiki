
## Variables that are always available
* today() (prints today's date)

## Variable names imported and cleaned up from Legal Server

* client (prints full name of the client)
    * client.name.first
    * client.name.middle
    * client.name.last
    * client.name.suffix
    * client.birthdate
    * client.age_in_years()
    * client.email
    * client.mobile_number
    * client.phone_number
* client.address (will print full address in block format)
* client.address.on_one_line() (will print full address on one line)
    * client.address.address (Street address)
    * client.address.unit
    * client.address.city
    * client.address.state
    * client.address.zip
* advocate
* advocate.email
* adverse_parties (list, separated by a comma and with the word and before the last entry if multiple entries)
* adverse_parties[0] (first adverse party: keep adding to get the rest)

## Variables from Legal Server that aren't cleaned up
Note: we could make more variables available by adding them to the case profile--not as selects but as just a display of the variable. They come into Docassemble using Legal Server's internal field name.

* additional_language_information
* adverse_parties
* all_phone_numbers
* case_email
* date_of_birth
* full_address
* id
* initiating_user
* initiating_user_email_address
* intake_date
* interpreter_needed
* name
* problem_statement
* referred_by
* sidebar_address
* sidebar_advocate
* sidebar_assignment_office
* sidebar_assignment_program
* sidebar_disposition_current_level_of_service_case_status_date_open
* sidebar_domestic_violence
* sidebar_email
* sidebar_funding_code
* sidebar_home_phone
* sidebar_lpc
* sidebar_mobile_phone
* sidebar_primary_assignment
* sidebar_slpc
* sidebar_unsafe_address
* social_security
* state_representative
* state_senator