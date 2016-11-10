Welcome to the KlinValidator wiki!

This class can validate arrays of values according to given rules.

It can take definitions of rules to be applied to each entry of an array to be submitted with values to validate.

The class can take an array with values to validate with the previously defined rules.

It uses regular expressions to validate values by each rule. Currently it can validate values as email, URLs, IP addresses, integers, floats, booleans, minimum, maximum and exact length, and regular expression matching.

# Code usage:

**First, reference the file at the top of your source code.**
> require_once (‘path_to_the_file/KlinValidator.php’);

**Now, validate.**
` $validator = new KlinValidator();`

 `$validator->addRules('firstName', 'first name', ['required', 'alphanum', 'minlen[3]', 'maxlen[50]'])`
            `->addRules('age', 'age', ['required', 'int'])`
            `->addRules('email', 'email', ['required', 'email'])`
            `->addRules('password', 'password', ['required', 'minlen[6]'])`
            `->addRules('confirmPassword', 'confirm password', ['required', 'matches[password]'])`
  
   `if ($validator->validated($_POST)) {`
      `echo 'Validation successful'; // or process the request`
   `} else {`
      `echo $validator->validationErrors;`
   `}`
