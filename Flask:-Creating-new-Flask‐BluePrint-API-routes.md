
When you're learning to create new API routes, you're probably going to feel intimidated to 'mess something up', but if you follow this guide, you'll see that, while it does take some time to get the hang of this stuff, mistakes can be rolled back by simply commenting out errant code, or at the very worst, disabling your 'views' file.

Speaking of `views` files, the first thing you will need to do is create a new views file of your own, where you will define your new routes.  The easiest way to do that is to simply copy paste from the original `public/views.py`, or from a template that you will find in this wiki or in the window below.  (note: Eventually, your routes should end up in the main views file, this duplicate strategy is for safe testing and development.)

After that, rename the file to something unique and brief that you will use as an extension for all of your 'mirror' files.  When I did this, I just slapped a `_sister` to the end of all my files and important variables where confusion might become an issue, so `csrf_token` became `csrf_token_sister`, `home.html` became `home_sister.html`, and `views.py` became `views_sister.py` (to be clear, when I say 'became' I mean I made an extra, not a replacement!).  By keeping a common naming convention like this, and using it any time there could be confusion, I had no problem confusing which file to use at which time.

By the end, your file should look about like this:
```
from flask_login import current_user, login_required, login_user, logout_user
from flask import (
    Blueprint,
    render_template,
    request,
    session,
    jsonify
)

from edurange_refactored.user.models import User,GroupUsers, ScenarioGroups, Scenarios, StudentGroups,  Responses, Notification
from edurange_refactored.extensions import db, csrf_protect

db_ses = db.session

blueprint_routing_sister = Blueprint('public_sister', __name__)

csrf_protect.exempt(blueprint_routing_sister)
```



  As you can see, the number of imports you should need at this point should be fairly low, and I think you'll find you won't need a lot more for most things apart from what's included here. That said, never forget you have the original `views.py` to lean on in case you're feeling like something is missing...

The first thing we need to do is declare a **new** BluePrint instance.  That's this line: ```blueprint_routing_sister = Blueprint('public_sister', __name__)``` Obviously you want to name it something else like earlier mentioned.  Where you see `public_sister`, that is the directory name I used for my extra file, but you can/probably should just leave it in the regular public folder. That's your call.

Next, we'll **import** the currently existing db session and make a reference of it with ```db_ses = db.session```. (you can use any name but that is our convention, so to keep things clear, that's recommended). You'll use this `db_ses` instance reference variable for all your database queries.

The next line is very important, and isn't as bad as it looks.  Basically, we have two different CSRF token schemes running currently, one for the legacy app, and one for Edurange-React.  This line will disable the protection that the legacy app will try to impose on your routes, which we don't want. ```csrf_protect.exempt(blueprint_routing_sister)```.  To be clear, your route will still be protected if you choose to do so by way of a CSRF token check (which you definitely should do for production, but is okay to skip for early development).  There will be a whole other section on tokens, though, so for now we just disable it and move on.


