### Quick set up guide.

1. clone the repository
1. `pip install -r requirements.txt`
    - note: must be Django 1.9 (>=2.0 is not compatible)

### Setting up 'test_project'
1. `cd /test_project`
1. `python manage makemigrations test_app`
1. `python manage migrate`
1. `python manage loaddata test_app/fixtures/stock_test_data.json`
1. `python manage loaddata test_app/fixtures/indicator_test_data.json`
1. `python manage autocompleter_init --store --name mixed
