# Code Standardization with Laravel Pint

The project will use Laravel Pint as an automatic code formatting tool to maintain a consistent programming style among all team members.

**Installation**

Laravel Pint is installed as a development dependency using Composer:

`composer require laravel/pint --dev`

**Usage**

To check and format the project's code, run:

`./vendor/bin/pint`

This command will review the PHP files in the project and automatically apply the necessary formatting corrections.

It can also be run in test mode to identify which files require changes without modifying them:

`./vendor/bin/pint --test`

**Workflow**

Laravel Pint must be executed before making a `commit` or `push` to the repository. This ensures that all team members follow the same formatting standard and prevents unnecessary differences in the code.