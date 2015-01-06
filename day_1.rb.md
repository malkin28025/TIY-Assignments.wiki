Strings

What does it mean? It's a group of numbers or letters between single or double quotation marks.

How do you make one? Single Quote Strings - with few exceptions, what you type in to the single quoted string becomes the string's value. 
puts 'the result is #{2+3}'         #=> the result is #{2+3}
                     Double Quote Strings- Ruby performs expression interpolation or value insertion.
puts "the result is #{2+3}"         #=> the result is 5

Why would you want one of those? You can add variables to personalize to personalize web pages and also compare and contrast assigned values. 

What can you do with a strings? You can add a list of choices such as job skills or states to better identify a individual user.


Arrays

What does it mean? It's a list of variables in your computer, slotted through the use of square brackets, [ ].

How do you make one? Breeds = ['Labrador Retriever' , 'German Shepherd' , 'Standard Poodle']

                     puts Breeds
                     Labrador Retriever
                     German Shepherd
                     Standard Poodle

                     puts Breeds[1]
                     German Shepherd

                     puts Breeds[2]
                     Standard Poodle

Why would you want one of those? You can manipulate the list in order to represent a certain variable.

What can you do with a arrays? You can separate the variables alphabetically 
teams= [ 'Penguins', 'Flyers', 'Red Wings', 'Blackhawks', 'Bruins' ]

teams.sort
["Blackhawks", "Bruins", "Flyers", "Penguins", "Red Wings"]


Hashes

What does it mean? Are similar to arrays however they use braces{ } rather than the square brackets [ ] made up of two objects: one for the key, and one for the value. { cello:    'string' } The key is in the left column while the value is in the right. Keys are unique while values can relate to many keys.

How do you make one? Hockey_positon = {
                     Crosby:     'Centre'
                     Jagr:       'Right Wing'
                     Fleury:     'Goaltender'
                     Malkin:     'Centre'
                    }
                     Hockey_positon[ :Fleury] #=>  'Goaltender'
                     27

Why would you want one of those? You can sort variables to make a list of similar variables or find out how many of a certain variable exists. 

What can you do with a arrays? You can add a list of choices for a web page so variable can be categorized.


Regular Expressions

What does it mean? Let's you specify a pattern of characters within a string.t's a group of numbers or letters between single or double quotation marks typically written /pattern/ or %r{pattern}.

How do you make one? #!/usr/bin/ruby

line1 = "Cats are smarter than dogs";
line2 = "Dogs also like meat";

if ( line1 =~ /Cats(.*)/ )
  puts "Line1 contains Cats"
end
if ( line2 =~ /Cats(.*)/ )
  puts "Line2 contains  Dogs"
end

Line1 contains Cats

Why would you want one of those? You can search a list and replace variables to something more appropriate. 

What can you do with a regular expressions? #!/usr/bin/ruby

phone = "2004-959-559 #This is Phone Number"

# Delete Ruby-style comments
phone = phone.sub!(/#.*$/, "")   
puts "Phone Num : #{phone}"

# Remove anything other than digits
phone = phone.gsub!(/\D/, "")    
puts "Phone Num : #{phone}"

Phone Num : 2004-959-559
Phone Num : 2004959559

M- Create a new Issue with these tasks!
S- Estimate all the top-level tasks with T-shirt sizes: S, M, L, XL
S- Begin your wiki (please finish this by 5 so I can use the feedback in shaping plans for tomorrow)
L- Create a new page in your TIY-Assignments wiki called Assignment Evaluation. Write down your thoughts on the prework. Were the expectations clear? What parts really connected with you? Could any topics have been presented better? Was any of the assignment a review for you?
L- Create a second page in your TIY-Assignments wiki called Light Bulbs. Write down things about Ruby and git that you understand already.
L- Create a third page in your TIY-Assignments wiki called Things I Don't Get Yet. Write down current struggles.
S- Edit your wiki (please do these as your final tasks)
Add your thoughts on this assignment to the Assignment Evaluation page. Same guidelines as for the prework, plus: Did the lecture feel connected to the assignment? How long did you spend on the whole thing? How long did you estimate before you started?
S- Update Light Bulbs and Things I Don't Get Yet to reflect how you feel at the end of the day.
Use the Terminal in your computer to:
XL- create a branch of your TIY-Assignments repo which you cloned from GitHub, called feature/01--I-love-my-gramma(r), with git branch
XL- switch to the branch you just created with git checkout
XL- Create at least one file and directory as described above in Deliverables.
XL- Add and commit your work with git status, git add, and git commit
XL- Push your commits to Github with git push
XL- In Github, open a PR from feature/01--I-love-my-gramma(r) into master
S- Data Types -- Document what you know about the four data types we've worked with and commit once for each data type. I've outlined the format you should use below, using as an example a special bonus data type!
S- Checkpoint: Created and committed an empty file called docs/data_types.md!
S- Checkpoint: Committed documentation of the first data type!
S- Checkpoint: Committed documentation of the second data type!
S- Misson Complete: Commited documentation of all data types!
XL- Try Git.









