# Fresh Start on Tests! )
1. pip install `django-nose`, `factory-boy`, `coverage`
2. local.py
    ```
    base.INSTALLED_APPS += ['django_nose']
    TEST_RUNNER = 'django_nose.NoseTestSuiteRunner'
    ```

for running test with coverage `./manage.py test --with-coverage`

for using previous db `./manage.py test --keepdb`

coverage report `coverage report`

exclude folders from coverage report `coverage report -omit=venv/\*`

## Django cms


- WebTest
- FuctoryBoy
- LiveServerTestCase
- @override_settings()

### django.test.client.Client

    def testPostAuthenticatedUser(self):
        data = self.getValidData(Article.objects.get(pk=1))
        self.client.login(username="normaluser", password="normaluser")
        self.response = self.client.post("/post/", data)
        self.assertEqual(self.response.status_code, 302)
        self.assertEqual(Comment.objects.count(), 1)

### less middleware
django.test.client.ResponseFactory

    def test_post_ok(self):
        request = RequestFactory().post(reverse('ch_location'), {'location_id': 77})
        request.cookies = {}
        response.change_location(request)
        self.assertEqual(response.cookies['LOCATION'].value, '77')
        self.assertEqual(response.status_code, 302)

SmokeTest - if it doesnot smoke, then it is allright

    def test_password_recowery_smoke(self):
        resopnse_recover = self.client.get(reverse('pass_recover'))
        self.assertEqual(response_recover.status_code, 200)
        # test for string from template )
        self.assertContains(response_recover, u"Восстановление пароля")
        # check if template war rendered
        self.assertTemplateUsed(response_recover, 'password_reset/recovery_template.html')

[mock](http://www.voidspace.org.uk/python/mock/)

    real = someClass()
    my_mock = MagickMock(name='method')
    real.method = my_mock
    my_mock.called

    from django.test.utils import override_settings
    @override_settings(APPEND_SLASH=False, MIDDLEWARE_CLASSES=(common_middleware,))
    def test_flatpage_doesnt_require_trailing_slash(self):
        form = FlatpageForm(data=dict(url='/no_trailing_slash', **self.form_data))
        self.assertTrue(form.is_valid())

[django-any](https://github.com/kmmbvnr/django-any)

    from django_any import any_model
    class TestMyShop(TestCase):
        def test_order_updates_user_account(self):
            account = any_model(Account, amount=25, user__is_active=True)
            order = any_model(Order, user=account.user, amount=10)
            order.proceed()
            account = Account.objects.get(pk=account.pk)
            self.assertEquals(15, accountAmount)

[factory boy](https://github.com/dnerdy/factory_boy)

    import factory
    from models import MyUser
    class UserFactory(factory.Factory):
        FACTORY_FOR = MyUser
        first_name = 'John'
        last_name = 'Doe'
        admin = False

factory boy can create instance not saved to database

`user = UserFactory.build()`

[django-nose](https://github.com/jbalogh/django-nose)

    $ pip install django-nose
    INSTALLED_APPS = ('django_nose')
    TEST_RUNNER = 'django_nose.NoseTestSuiteRunner'
    $ manage.py test apps.comments.test
    # start only failed tests
    $ manage.py test --with-ids --failed
    # start debugger when test failed
    $ manage.py --pdb-failures

for selenium tests

    from nose.plugins.attrib import attr
    
    @attr(speed='slow', priority=1)
    $ nosetests -a speed=slow
    # start test in 2 parallell processors
    $ manage.py --processes=N

    class SimpleViewTestCase(TestCase):
        def test_simple_view(self):
            response = self.client.get("/")
            self.assertEqual(response.templates[0].name, 'temlate.html')
            respose2 = self.client.post('/')
            self.assertEqual(respose2.templates[0].name, 'template.html')
            response3 = self.client.post('/', {'count': 1})
            self.assertEqual(response3.templates[0].name, 'success.html')

    def test_library_urls(self):
        self.assertEqual(reverse('library:take'), '/take/')
        self.assertEqual(reverse('library:return'), '/return/')

    def test_get_book_view_unauth(self):
        respose = self.client.post('/take/', {"isbn": '1234-45-45'})
        self.assertEqual(response.status_code, 301)
        self.client.login(username='ivan', password='durak')
        response = self.client.post('/take/', {'isbn': '1234-456-1'})
        self.assertEqual(response.status_code, 200)

    def test_get_book_view__isbn(self):
        self.client.login(username='ivan', password='durak')
        response = self.client.post('/take/', {'isbn': '1234-456-1'})
        self.assertEqual(response.status_code, 200)
        self.assertIn('book', response.context)
        self.assertEqual(response.context['book']['title'], u'Капитал')
        self.assertEqual(response.templates[0].name, 'take_success.html')
        self.assertEqual(get_user_books_count(self.ivan), 1)
        self.client.post('/take/', {'isbn': '1231-123-123'})
        self.assertEqual(get_user_books_count(self.ivan), 2)
        self.assertIn(self.books[0], get_user_books(self.ivan))
        self.assertIn(self.books[2], get_user_books(self.ivan))

### tips from brasil chick
#### 1. test 200

    def test_should_request_and_be_success(self):
        response = self.client.get('/posts')
        self.assertEqual(200, request.status_code)

##### 2. test context (the posts should just existts, without any value)

    def test_should_have_posts_on_ctx(self):
        response = self.client.get('/posts')
        self.assertIn('posts', response.context_data)

#### 3. some crazy brazil shit

    def test_should_list_posts_in_chronological_order(self):
        r = self.client.get('/posts')
        expected_posts = [p1, p2, p3, p4] # keep the order
        self.assertQuerySetEqual(r.context_data['posts'], expected_posts)

django.test.TestCase - every method is a transaction. transactions is slow

### from crazy american guy

    # functional_tests.py
    import unittest
    from selenium import webdriver
    
    class HomePageTest(unittest.TestCase):
    
        def setUp(self):
            self.browser = webdriver.Firefox()
    
        def tearDown(self):
            self.browser.quit()

        def test_home_page(self):
            self.browser.get('http://localhost:8000')
            self.assertIn('Django', self.browser.title)
            self.fail('Finish the test!')
    
    if __name__ == '__main__':
        unittest.main()

    # test.py
    from django.test import TestCase
    from django.http import HttpRequest
    
    from lists.views import home_page
    
    class HomePageViewTest(TestCase):
        def test_home_page_returns_correct_html(self):
            request = HttpRequest()
            response = home_page(request)
            self.assertIn('<title>To-Do-List</title>', respose.content)
            self.assertTrue(response.content.startswith(''))
            self.assertTrue(response.content.endswith(''))

        def blalbla(self):
            inputbox = self.browser.find_element_by_id('id_new_item')
            self.assertEqual(inputbox.get_attribute('placeholder'), 'Enter a to-to item')
            inputbox.send_keys('Some string')
            inputbox.send_keys('\n')  # as if it was enter
        def blobla(self):
            table = self.browser.find_element_by_id('id_list_table')
            rows = table.find_elements_by_tag_name('tr')
            self.assertTrue(
                any(row.text == '1: Buy peacock feathers' for row in rows)
            )