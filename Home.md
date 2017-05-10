Spring MVC:

Validations for property values: @Size annotation specifies the min length and max length of values.

@Size(min=2,max=30)
private String hobby;

To activate the above annotation, we need to put @Valid along with @ModelAttribute. when binding the bean, spring mvc will check the values at the time of binding

We can achieve using JSR 303/349 annotations or hibernate validator