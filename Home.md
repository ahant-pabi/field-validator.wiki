# User Guide

The intention behind making this library is to minimize the cumbersome or repeated code we write to do basic input validations. It facilitates validations from simple _null_ checks to zip code, Email and more complex custom classes etc. The library is written in _Kotlin_ language.

## Internal Structure

It works based on annotations assigned to individual fields of a class. The library consists of 3 main components such as `annotations`, `validators` and `validation types`.

1. Annotations : They are used to provide information about the fields. There are 2 annotations which are `FieldInfo` and _CollectionType_
2. Validators : They actually do the validation. A field can be associated with at most one `validator` which can be declared using `FieldInfo` annotation. Currently, there are 7 different types of `validators` available.
3. Validation Types: The inform the `validator` what needs to be done when the field validation fails. The available options are `FAIL_FAST` and `CONTINUE`.

At the end of the validation, it returns an error message (if validation type is `FAIL_FAST`) or a `Set` of error messages when validation type is `CONTINUE`.

## The Annotations 
* FieldInfo : It provides most of the information about the field needed to perform the validation. It has 3 properties

             `name`: This is name of the field used in error messages. If none provided, it considers the declared field or variable name.

             `optional` : It tells if a field is optional or required. The default value is `true` which means every field is considered as `optional`, by default.

             `validatorType` : The validator associated with the field. The default validator is `DEFAULT`.
* Collection Type : It tells that the field is of collection type. It has only one property `minSize` which has a default value of 1.

## The Validators
* `DEFAULT` : It is default validator if none is provided and it does nothing.
* `STRING` : It operates on `String` values and checks if they are are not blank means not `null` and not `empty`.
* `PHONE` : This is an extended version of `STRING` and validates a phone number.
* `ZIP` : Another extended version of `STRING` which validates zip code or postal code. Current support is for only **_Indian_** zip codes.
* `EMAIL` : Again, extended from `STRING` which validates email addresses.
* `DATE` : One more `validator` extended form `STRING` which validates date fields. Current support is for only **_Indian_** date format (dd/mm/yyyy).
* `CUSTOM` : This `validator` can be used to associate fields with custom class types which operates on all of its declared fields or variables.

## The validation Types
* `FAIL_FAST` : It tells that the validation must stop as soon as it encounters a failed scenario means the field validation has failed. Because of this nature, it will only return at most one error message.
* `CONTINUE` : This tells that the validation should continue for all declared fields even if some of them fail. It's helpful in cases where we want to collect all the failed scenarios or messages.

## Usage
The main class which is used to initiate the validation is `RequiredFieldValidator` which is a _Singlton_ class. It has a single `public validate` method as mentioned below.

`public final fun validate(type: Any, validationType: FieldValidationType): Set<String>`. It takes 2 arguments
* type : The object on which validation needs to be performed
* validationType : One the validation types, `FAIL_FAST` or `CONTINUE`.

### Usage Example
_Kotlin_ : `val result = RequiredFieldValidator.validate(personInstance, FieldValidationType.FAIL_FAST)`

_Java_ : `Set<String> errors = RequiredFieldValidator.INSTANCE.validate(personInstance, FieldValidationType.FAIL_FAST);`

### Sample Class using annotations(in _Kotlin_)
	import com.github.ahant.validator.annotation.CollectionType
	import com.github.ahant.validator.annotation.FieldInfo
	import com.github.ahant.validator.validation.FieldValidatorType.CUSTOM
	import com.github.ahant.validator.validation.FieldValidatorType.EMAIL
	import com.github.ahant.validator.validation.FieldValidatorType.PHONE
	import com.github.ahant.validator.validation.FieldValidatorType.STRING
	import java.util.Date

	class Person {
		@FieldInfo(validatorType = STRING, optional = false)
		var fullName: String? = null
		var birthDate: Date? = null
		var gender: Gender? = null
		@FieldInfo(name = "contactNumber", validatorType = PHONE, optional = false)
		@CollectionType
		var contactNumberList: List<String>? = null
		@FieldInfo(validatorType = CUSTOM)
		var address: Address? = null
		@FieldInfo(name = "email", validatorType = EMAIL)
		var emailAddress: String? = null
		@FieldInfo(optional = false)
		val score: Int = 0
	}

### Sample Class using annotations(in _Java_)
	import com.github.ahant.validator.annotation.CollectionType;
	import com.github.ahant.validator.annotation.FieldInfo;
	import java.util.Date;
	import java.util.List;
	import static com.github.ahant.validator.validation.FieldValidatorType.CUSTOM;
	import static com.github.ahant.validator.validation.FieldValidatorType.EMAIL;
	import static com.github.ahant.validator.validation.FieldValidatorType.PHONE;
	import static com.github.ahant.validator.validation.FieldValidatorType.STRING;

	public class Person {
		@FieldInfo(validatorType = STRING, optional = false)
		private String fullName;
		private Date birthDate;
		@FieldInfo(optional = false)
		private Gender gender;
		@FieldInfo(name = "contactNumber", validatorType = PHONE, optional = false)
		@CollectionType
		private List<String> contactNumberList;
		@FieldInfo(name = "identificationMark", validatorType = STRING)
		@CollectionType
		private List<String> identificationMarkList;
		@FieldInfo(validatorType = CUSTOM, optional = false)
		private Address address;
		@FieldInfo(name = "email", validatorType = EMAIL)
		private String emailAddress;	
	}