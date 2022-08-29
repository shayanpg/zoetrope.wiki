How to contribute to the project

## FAQ

**Q**: How do I reset a user's remaining API calls?

**A**: access the Django shell (`python manage.py shell`), run `from accounts.models import Profile`, then update with `Profile.objects.filter(email=USER_EMAIL).update(api_calls_remaining=DESIRED_NUMBER)`