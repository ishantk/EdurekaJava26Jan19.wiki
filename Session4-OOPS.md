OOPS -> Object Oriented Programming Structure
		Object -> Main Focus

		Real Life
			|Object|
			Anything which you can see touch feel is an Object!
			Object is a Real Time Entity !!
			Anything which is existing in reality !!
			eg:
				Chair, Table, Laptop, Mobile, Shoe, Fan, Apple, Orage ....

			|Class|
			Representation how an object will look like !!
			Drawing of an Object !!
			Blueprint for an Object !!


			Generalization : We are generalizing chair an table as furniture
			Chair is an Object
			Table is an Object
			Furniture is Class	


			Chair is an Object, drawing of chair is its class !!
			Table is an Object, drawing of table is its class !!

			Chair and table have different representations hence they have different classes !!

			What do you think, what should come 1st in mind ??
			Object or Class ??

			> Object
			1. Think of an Object
			2. Draw/Represent an Object
			3. From drawing create an Object

			Object Oriented and not Class Oriented !!

			Computer Science:
				Object :
					Multi Value Container !!
					It can hold lot of data !!
					Homogeneous or Hetrogeneous !!

					eg: GemoetryBox  
						All the pencils 				    -> Homogeneous
						Pencil, Eraser, Sharpner, Scale etc -> Hetrogeneous


				Class : 
					Textual Representation how an Object will look like in memory		
					We program i.e. we write structure of an object using class !!

					When we are writing code, with help of class we are just describing object !!
					Whatever you write in class that is actually property of object !!

					We define the object textually !

					class GeometryBox{
						// Details of Object and Not of Class
						int pencils;
						int erasers;
						boolean scale;
						String color;
					}



			> Object
			1. Think of an Object
			2. Draw/Represent an Object
			3. From drawing create an Object

			---------------------
			1. Think of an Object
			---------------------

			Identifying an Object !!
			> By looking into data which is huge in size and can be stored as in container
			Being it any app we need to register as a user

			User is an Object -> Since it has lot of data asociated with it !!
			
			User
				name
				phone
				email
				gender
				age
				address
				.
				..
				...

			Uber App
				Ride -> Is an Object
					source
					destination
					typeOfCab
					driver
					.
					..
					....

			Amazon
				Product
					pid
					name
					brand
					price
					color
					weight
					.
					..
					...			

			Think of an Object (Computer Science)
				ObjectName -> Attributes		

			CreditCard -> Object
				// Attributes
				number 
				name
				validity
				cvv

			Pet -> Object
				name
				breed
				age
				.
				..
				....

			----------------------------
			2. Draw/Represent an Object
			----------------------------
			// Write Textually Structure of Object
			// Textual Representation of user Object
			class User{
				// Attributes : Property of Object and Not of class
				String name;
				String phone;
				String email;
				char gender;
				int age;
				String address;
			}

			------------------------------
			3. Create an Object from Class
			------------------------------

			// Object Construction Statement
			User uRef = new User();

			What is Class 
			What is Object
			static vs non static
			static  	-> Property of Class
			non static 	-> Property of Object

			--------------------


			Inheritance

			Amazon e-Commerce

				Generalization !!
				Product	-> Parent
					pid
					name
					brand
					price

				MobilePhone IS A Product -> Create a relationship
					os
					ram
					memory

				Shoe IS A Product
					size
					color
					weight

				Laptop IS A Product
					screensize
					ram
					processor
					.
					...	

				MobilePhone is extension of Product	
				Shoe is extension of Product
				Laptop is extension of Product

				Code Reusability Concept !!

				class Product{

				}

				// Inheritance
				class MobilePhone extends Product{

				}


				// Inheritance:
					Object to Object
						non static

					Class to Class
						static



				// Can Be:
				
				1. Single Level
				A
				|
				B

				class A{

				}

				class B extends A{

				}


				2. Multi Level
				A
				|
				B
				|
				C

				class A{

				}

				class B extends A{

				}

				class C extends B{

				}

				3. Multiple
				A   B
				  |
				  C

				class A{
				
				}

				class B{

				}  

				class C extends A,B{ // NOT SUPPORTED IN JAVA

				}

				4. Hierarchy
				A
				|
			  B   C

			  	class A{

			  	}

			  	class B extends A{

			  	}

			  	class C extends A{

			  	}

			  	5. Hybrid
			  	A
			  	|
			  	B
			  	|
			  	C
			  	|
			  D   E
			  	  |
			  	  F	















