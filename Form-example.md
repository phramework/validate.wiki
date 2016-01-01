```php
<?php

require './vendor/autoload.php';

use \Phramework\Validate\EmailValidator;
use \Phramework\Validate\StringValidator;
use \Phramework\Validate\DateValidator;
use \Phramework\Validate\BooleanValidator;
use \Phramework\Validate\ObjectValidator;
use \Phramework\Validate\UnsignedIntegerValidator;

/**
 * @throws Phramework\Exceptions\MissingParametersException
 * @throws Phramework\Exceptions\IncorrectParametersException
 */
function registration()
{
    $validationModel = new ObjectValidator(
        [
            'email'      => new EmailValidator(3, 100),
            'name'       => new StringValidator(3, 100),
            'birth_date' => new DateValidator(),
            'newsletter' => (new BooleanValidator())
                ->setTitle('Receive newsletter')
                ->setDefault(false),
            'frequency'  => (new UnsignedIntegerValidator(1, 7))
                ->setDescription('Emails per day')
                ->setDefault(1)
        ],
        ['email', 'name', 'birth_date'],
        false //additionalProperties
    );

    $value = $validationModel->parse((object)[
        'email'      => 'nohponex@gmail.com',
        'name'       => 'Xenofon Spafaridis',
        'birth_date' => '1900-01-01',
        'frequency'  => '4'
    ]);

    return $value;
}

registration();
```