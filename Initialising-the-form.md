Before any fields are added to a form, the form must be set up and initialised.

This is done with a single command and should be directed to a variable:-

      $Script:TestForm = Initialize-Form

This will create a form object that will be used throughout the project.  I will usually make the variable a script variable so that it is readable from within and functions that might call it.