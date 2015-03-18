# Rose::HTML::Objects

## Overview ##

[Rose::HTML::Objects](http://search.cpan.org/dist/Rose-HTML-Objects/) is a framework for creating a resuable set of form and field widgets as mutable Perl objects that can be serialized to HTML or XHTML for display purposes. On the Perl side, these objects are treated as abstract entities that can be fed input and will produce output in the form that is most convenient for the programmer. (E.g., pass a DateTime object to a date picker field to initialize it, and get a DateTime object back from the field when asking for its value).

[Fields](http://search.cpan.org/dist/Rose-HTML-Objects/lib/Rose/HTML/Form/Field.pm) may be simple (one standard HTML form field to one Perl field object) or [compound](http://search.cpan.org/dist/Rose-HTML-Objects/lib/Rose/HTML/Form/Field/Compound.pm) (a field object that serializes to an arbitrary number of HTML tags, but can be addressed as a single logical field internally). Likewise, [forms](http://search.cpan.org/dist/Rose-HTML-Objects/lib/Rose/HTML/Form.pm) themselves can be [nested](http://search.cpan.org/dist/Rose-HTML-Objects/lib/Rose/HTML/Form.pm#NESTED_FORMS).

Each field has its own customizable validation, input filter, output filter, internal value (a plain value or a Perl object, whatever is most convenient), output value (the value shown when the field is redisplayed), label, associated error, and any other metadata deemed necessary. Each field can also be serialized to the equivalent set of (X)HTML "hidden" fields. All HTML attributes are customizable.

All labels, errors, and messages used in the bundled form and field widgets are localized in several languages.  An extensible localization framework is provided, allowing new languages to be added and new HTML widgets to have their own localized labels, errors, and messages.

Forms are expected to be initialized with, and return an object or list of objects that the form represents. For example, a registration form could be initialized with and return a UserAccount object.

Users are encouraged to create their own library of reusable form and field widgets for use on their site.  A [private library creation API](http://search.cpan.org/dist/Rose-HTML-Objects/lib/Rose/HTML/Objects.pm#PRIVATE_LIBRARIES) is provided to make this as easy as possible.  The expectation is that the same kind of field appears in multiple places in any large web application (e.g., username fields, password fields, address forms, etc.) Each field encapsulates a set of values (e.g., options in a pop-up menu), labels, validation constraints, filters, and error messages. Similarly, each form encapsulates a set of fields along with any inter-field validation, error messages, and init-with/object-from methods. Nesting forms and fields preserves this delegation of responsibility, with each higher level having access to its children to perform inter-form/field tasks.

A base set of field objects representing the standard HTML form tags as well as a several [examples](http://search.cpan.org/dist/Rose-HTML-Objects/lib/Rose/HTML/Form/Field/DateTime/Split/MonthDayYear.pm#SEE_ALSO) of compound and other custom fields are included in the distribution. There are also basic [init-with](http://search.cpan.org/dist/Rose-HTML-Objects/lib/Rose/HTML/Form.pm#init_with_object)/[object-from](http://search.cpan.org/dist/Rose-HTML-Objects/lib/Rose/HTML/Form.pm#object_from_form) methods for forms.

See the following POD for more information on the most prominent features:

  * [Rose::HTML::Objects](http://search.cpan.org/dist/Rose-HTML-Objects/lib/Rose/HTML/Objects.pm)
  * [Rose::HTML::Form::Field](http://search.cpan.org/dist/Rose-HTML-Objects/lib/Rose/HTML/Form/Field.pm)
  * [Rose::HTML::Form::Field::Compound](http://search.cpan.org/dist/Rose-HTML-Objects/lib/Rose/HTML/Form/Field/Compound.pm)
  * [Rose::HTML::Form](http://search.cpan.org/dist/Rose-HTML-Objects/lib/Rose/HTML/Form.pm)
  * [Rose::HTML::Object::Message::Localizer](http://search.cpan.org/dist/Rose-HTML-Objects/lib/Rose/HTML/Object/Message/Localizer.pm)

## Resources ##

  * [Download](http://search.cpan.org/dist/Rose-HTML-Objects/)
  * [Mailing list](http://groups.google.com/group/rose-html-objects/)
  * [SVN repository](http://rose.googlecode.com/svn/trunk/modules/Rose-HTML-Objects/)
  * IRC: irc.perl.org#rdbo