Quick run down of the basics in the likely case I forget how this works. You're free to use it but be warned it's weird.

So to start, this thing registers every static field in classes that are annotated with `@RegisterContents` and passed into RapidRegister.register().
The field name is used as the path, $ are replaced with / to allow fancy directory stuff. 
You can use `@Exclude` to mark a field that should not be registered.

You'll usually have to initialize the object to be registered and assign it to the field. These fields can and should be final, the system doesn't need to edit them. Some types that only need an Identifier, primarily sound events, can be left blank and non-final and will be filled in at runtime.

To do dataGen you'll need to have a VM option called `rapidRegister.dataGen` that is a string that points to your resources directory, this will enable the system and it should do the rest for you. If you're working in a language other than English define `rapidRegister.lang` as your lang code as well. It defaults to `en_us` otherwise.