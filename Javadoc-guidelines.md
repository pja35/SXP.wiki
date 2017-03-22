# Credits

This guideline is adapted from [Liferay contribution guiding rules]( https://dev.liferay.com/participate/javadoc-guidelines ).

# Javadoc guidelines

Following these guidelines helps to ensure that **SXP** classes are documented sufficiently and consistently.

## Class Comments

The following information should be present in the following order in the class comment:

* Initial class description (paragraph/sentence)
     * **First sentence** - Should describe the class clearly and concisely. It should start with a verb (ex: "Provides the interface for ..."). (**required**)
     * **Followup sentences** - Support the first sentence with important points about the class. Note, these sentences show up in the description for the class but do not show up in the summary table for the class. (optional)
* Detailed class description (additional paragraph(s))
     * Provide more information on the class's purpose, abilities, and general role. For some classes (simple utility classes for instance) this additional information is not necessary if the initial paragraph provides an adequate description.
     * Usage examples or @link tags to where the class can be seen in use.
* @author tags for each author of the class, from first to most recent. (**required**)
* @see tags to other closely related classes whose Javadocs gives the reader a clearer picture of the purpose of this class.
* @since tags. (as applicable)
* @deprecated tags. (as applicable)

Example (class comment):
```
/**
 * Represents an example class. If a basic description requires more than one
 * sentence, include it in the first paragraph.
 *
 * <p>
 * Example of a second paragraph. Note the blank line between the first <p> tag
 * and the end of the first paragraph.
 * </p>
 *
 * @author Brian Wing Shun Chan
 * @see	   BigExample
 */
public class Example {
	...
}
```

## Method Comments

The following information should be present in the Javadoc comment on each method:

* A short, one sentence description of the method. It should start with a verb (ex: "Calculates the ratio..."). (**required**)
* Additional sentences and/or paragraphs providing more information on the method's purpose and function. Any information the user of the method would find useful should be included here, including special requirements, circumstances where it should/should not be used, etc. For many methods, this additional explanation is not necessary, particularly for getters and setters. (optional)
* Usage examples if necessary and possible. Trivial methods don't need examples, and if an example would be extremely large, simply @link to a place the method is used. (optional)
* If the method is only used in one or two places, @link to the methods it is called from. This helps later developers to understand its role in **SXP**.

The following information should always be present in the following order in the Javadoc tags for the method:

* @param - The method parameters, in order, with descriptions.
* @return - All possible return values, including null. If the method is void, do not include this.
* @throws - The exceptions the method can throw, in order, with explanations of what would trigger them.
* @see - (as applicable)
* @since - (as applicable)
* @deprecated - (as applicable)

Example (method comments):
```
/**
 * Returns the localized preferences values for the key, optionally using the
 * default language if the no localization exists for the requested
 * language.
 *
 * @param  preferences the preferences container
 * @param  key the preferences key
 * @param  languageId the primary key of the language
 * @param  useDefault whether to use the default language if no localization
 *         exists for the requested language
 * @return the localized preferences values. If useDefault is
 *         false and no localization exists for the requested
 *         language, an empty array will be returned.
 * @throws PortalException if a portal exception occurred
 */
public String[] getPreferencesValues(
	PortletPreferences preferences, String key, String languageId,
	boolean useDefault);
    throws PortalException;
```

### Method comments for interfaces and sub-classes

* **Interface method Javadoc** is *always* required.
* **Sub-class Method Javadoc** is required for methods of sub-classes that have differences from their parent class(es) that should be noted. Some examples are sub-class methods that have different behavior, different side-effects, and/or different requirements of their parameters. In most cases, the Javadoc must be manually transferred from the interface or super-class to the sub-class if you think the descriptions should stay the same. If the interface or super-class is in the same module as the sub-class, the Javadoc is transferred automatically.

## Top Tips

* If you're new to Javadoc, familiarize yourself with the [official Javadoc style guide]( http://www.oracle.com/technetwork/java/javase/documentation/index-137868.html ).
* Starting with an action word, describe what each class and method does.
* Avoid just restating the class or method name (e.g., Avoid `updateLocalization(...) → Updates the localization` **OR** `@param key the key`).
* Describe the most important details in the first sentence, because it is the only one shown in the class/method summary.
* Include all relevant tags (@param, @return, etc) for each method; without them, the method Javadoc is incomplete.
* Start a method description with Returns, if the method returns a value.
* Don’t explicitly refer to collections in descriptions (e.g., list of articles). Use, instead, the plural (e.g., the articles) or “all the” (e.g., all the articles).
* When referring to another class, try to either link using {@link entity} (e.g., {@link network.impl.advertisement.ItemAdvertisement}) or refer to the class in common terms (e.g., item advertisement). The first alternative provides direct access to the class's Javadoc, the second alternative makes for smooth reading.
* Avoid referring explicitly to parameters by name; instead, refer to them in general terms (e.g., class name ID instead of <code>classNameId</code>).
* Refer to primary keys explicitly, even when the parameter is an ID. For example, use *"the primary key of the something"* instead of *"the ID of the something"*.
* Begin boolean parameter descriptions with whether (ex: *"whether to initialize the node"*).
* Punctuate every class and method description (sentence or phrase) with a period.
* Only punctuate an initial description (sentence or phrase) for a method tag @param, @return, or @throws if it's followed by a sentence(s). Write followup text in complete sentences.
* Describe exceptions (e.g., @throws) in past tense.
* Only include a class's package in an @see and @link tag if the class is in another package. Refer to the Javadoc Linking subsection for comprehensive rules and examples on linking to other methods/classes.
* Don't wrap the first paragraph of a Javadoc comment with paragraph tags. Do wrap subsequent paragraphs with paragraph tags (e.g., `<p>second paragraph</p>`).
* Conform Javadoc to 80 columns, if possible.

## Build javadoc and format

To build a module's Javadoc HTML to the module's build/docs/ folder to see what it looks like, execute this:
```
./gradlew javadoc

```