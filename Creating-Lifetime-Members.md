Every so often the ICU nominates players for lifetime member status.
This means they do not have to pay on subscription.

However, the code to do this is not obvious. Once the following steps are executed, the player will appear in the LiveRatings page.

## Steps
1. Login to the ratings server.
2. Go to the Current ratings app directory:
```
$ cd /var/apps/ratings/current/
```
3. Run the production rails console:
```
/var/apps/ratings/current$ RAILS_ENV=production bin/rails console
```
4. Destroy old Subscription records for the player. This may not actually be necessary.
5. Create a new lifetime subscription for the player:
```
Subscription.create!(
 icu_id: <lifetime member's ICU id>,
 category: 'lifetime'
)
```
6. Now recalculate the ratings:
```
LiveRating.recalculate
```

You should now find your player in the live rating list. They will be on the next monthly rating list too.

## The Main Site
Changes are also needed on the main site. Look at Player and User records of existing lifetime members on that site for details.