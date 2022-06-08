  ## **Backend Decision**

The backend team decided to follow the recommendation under the problem statements page and design Profile just
like a new location, similar to the idea of Registration Form. This design adds a new Profile class, ProfileForm class,
APIProfileController, and updates the current AdminController. Since the recommended approach to this solution is
creating a new location similar to Registration Form, the Profile and ProfileForm will be handling the profile backend fields
and creation, that will be then, used by the APIProfileController to create, update, delete, and get profile(s) in the
iTrust2 system. The portion of the system that will be reused and updated to contain Profile information is the
AdminController which is now able to manage profile in the application. The Profile class is very similar with the
existing Registration Form class, in which is a plain old java object with name, address, state, and zip code fields, constructors,
getters and setters. The ProfileForm class is a form used for creating a new Profile, which will be parsed into an
actual object to be saved. Lastly, the APIProfileController is responsible for the interaction from frontend to be reflected
on the backend.