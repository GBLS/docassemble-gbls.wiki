# Explanation
All of the fields below are available inside a Docassemble interview when launched from Legal Server.
To reference them inside a Microsoft Word template, use {{ }} to surround the variable's name.

## Variables that are always available
* today() (prints today's date)

## Variable names imported and cleaned up from Legal Server

* ls_fields['case_email'] (email address for the case)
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
    * client.ssn
    * client.ssn_last_4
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

* ls_fields['additional_language_information']
* ls_fields['adverse_parties']
* ls_fields['all_phone_numbers']
* ls_fields['case_email']
* ls_fields['date_of_birth']
* ls_fields['full_address']
* ls_fields['id']
* ls_fields['initiating_user']
* ls_fields['initiating_user_email_address']
* ls_fields['intake_date']
* ls_fields['interpreter_needed']
* ls_fields['name']
* ls_fields['problem_statement']
* ls_fields['referred_by']
* ls_fields['sidebar_address']
* ls_fields['sidebar_advocate']
* ls_fields['sidebar_assignment_office']
* ls_fields['sidebar_assignment_program']
* ls_fields['sidebar_disposition_current_level_of_service_case_status_date_open']
* ls_fields['sidebar_domestic_violence']
* ls_fields['sidebar_email']
* ls_fields['sidebar_funding_code']
* ls_fields['sidebar_home_phone']
* ls_fields['sidebar_lpc']
* ls_fields['sidebar_mobile_phone']
* ls_fields['sidebar_primary_assignment']
* ls_fields['sidebar_slpc']
* ls_fields['sidebar_unsafe_address']
* ls_fields['social_security']
* ls_fields['state_representative']
* ls_fields['state_senator']