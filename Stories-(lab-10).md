# Stories <br>

**A) Regular client:**
1. User successfully registering for a new account.

Ulno currently lives in Brazil and does not have an account in the bank. He wants to apply for an account from the bank website, so he can become a client without physically visiting the office in Estonia due to the pandemic situation.

2. User trying to register for a new account but the verification failing.

Ulno currently lives in Brazil and does not have an account in the bank. When applying for an account through the bank website, he wants to be immediately notified if something goes wrong during account creation and what exactly needs fixing, so that he can correct any mistakes and continue with the opening of his account without having to wait for instructions from a bank representative the next day due to the time differences between Brazil and Estonia.

3. User looking at his account details.

Ulno has an account in the bank and is expecting a message from the bank. He wants to see his account details, so he can verify that his contact details are up-to-date and the bank can reach him through his email.

4. User choosing the default currency.

Ulno lives in Brazil and so is used to dealing in Brazilian reals. He wants the app to show his money in reals too. He logs into the app and selects the account overview and then in the overview page chooses Brazilian real as the default currency and confirms the change.

5. User checking his transactions history.

It’s the end of the month and Ulno is wondering where all his money went. He logs into the app and selects the transfers view. He is then shown all transfers he has made or received. He is also able to click on them to see all available details about a specific transaction.

6. User trying to make a new transaction and the recipient’s details verification failing.

Ulno’s phone bill deadline has been reached and he has to pay it as soon as possible. However in his hurry he makes a mistake when putting the phone companies details in the transaction. Ulno wants to see that the recipient’s detail verification fails after clicking the confirm button so that he can correct the mistake without losing more time.

7. User trying to make a new transaction without having enough available funds.

Ulno wants to pay back the money he had borrowed from Alice. Since they live in different cities, he can’t do it in cash and has to use an online transaction instead. He opens the bank’s web app, inserts the correct username and password and logs in to his account. He then tries to make a new transaction, but after inserting Alice’s info and the desired amount and confirming it, he is notified that he doesn’t have enough available funds. 

8. User successfully making a new transaction.

Ulno recently got his paycheck so he now has enough money to pay back the money he borrowed from Alice. He logs in to his account and creates a new transaction with Alice’s information and the correct amount. After confirming it, he is notified that the transaction was successful.

9. User checking his account balance.

Ulno wants to see how much money he has left after paying back Alice’s money. He logs into his account and chooses to see his account balance. The balance is showed to him. 

10. User requests account deletion.

Ulno is tired of having a bank account. He does not want to have digital money anymore. He opens the bank’s website, inserts the correct username and password. System redirects Ulno to the greeting pageto congratulate Ulno on successful login. Ulno opens his account information page. He scrolls down and clicks on the delete account. System asks for confirmation from Ulno. Ulno says yes. System sends account deletion request to admin.

11. User tries to log in with incorrect login credentials.

Ulno has a bad memory. Because of that he can’t remember his bank password. He opens the bank's website. System asks him for credentials. Ulno inserts username and password. The system tries to verify credentials but fails. The message about the wrong password is shown to Ulno. 

12. User selects a transaction amount and creates a transaction code/string.

It is the end of the month and Ulno wants to pay the utility payment from the application and he selects the electricity utility payment and creates a new transaction to pay the utility. He enters the amount of the payment and the transaction code into the system.

13. User enters a transaction code incorrectly and is shown an error.

Ulno enters the amount of the payment and the transaction code into the system and clicked the payment button but the transaction code is incorrect and he receives an error from the system which says that the transaction code was entered incorrectly.

14. User enters a transaction code correctly and a transaction takes place.

Ulno enters the amount of the payment and the transaction code into the system and clicked the payment button. The transaction code is correct and he receives a confirmation message from the system which says that the transaction took place successfully.


**B) Admin:**
1. Admin trying to create a new account from scratch but the verification failing.

Ishaya has a bank account with admin permissions. His friend Ulno wants to have a bank account too. Ulno asks Ishaya to create a bank account. Ishaya opens bank’s admin login page. He inserts the correct username and password. The system greets Ishaya of successful login. Ishaya clicks on the create account button. The system prompts Ishaya to insert basic account information (name, email, phone, address). Ishaya does that. After clicking submit Ishaya is greeted with an error message - “The email inserted isn’t correct”. He looks over the account information and sees that instead of filling in Ulno’s correct email ulno@ulno.ulno he had inserted ulno@ulno as the email.

2. Admin successfully creating a new account from scratch. 

Ishaya has a bank account with admin permissions. His friend Ulno wants to have a bank account too. Ulno asks Ishaya to create a bank account. Ishaya opens bank’s admin login page. He inserts the correct username and password. The system greets Ishaya of successful login. Ishaya clicks on the create account button. The system prompts Ishaya to insert account information. Ishaya does that. System successfully verified account information. Account is created. System shows Ishaya new account information. 

3. Admin verifying/creating a new account requested by a regular client.

Ulno has a bank account with admin permissions. His friend Ishaya also wants to use the bank for demoing. Ishaya has already filled out the application and sent it to the bank. Ulno opens the view showing him all new account applications and sees Ishaya’s name there. He selects Ishaya’s application and checks over the information. He’s satisfied that the information is all there and seems correct, he then clicks on verify and now Ishaya’s account has been verified and activated. Ishaya is also sent an email about his account being finally active.

4. Admin adding money to an account (making a seed transaction).

Einar has a bank account with admin permissions. He wants to show off how the newly built bank application works to his friends. First, he logs into the admin part of the site. He then selects the “Create a seed transaction” view. There he is greeted with a form where he has to input an account number, amount of money to be inserted to the account, transaction description. He inputs his own account number, 100€ and puts “test” as the description. After doing that he clicks on submit and Einar can now see that his account has an extra 100€ in it.

5. Admin modifying a single transaction.

Admin login to the system and in the admin dashboard he clicks "show all transaction  button" and he looks at all transactions in the list and he clicks any of them to see details of it and he clicks the "change transaction details" button and changes details of the transaction successfully.

6. Admin modifying a single account successfully.

Ishaya has a bank account with admin permissions. His friend Ulno wants to change the email address of his account. Ulno asks Ishaya to change it for him. Ishaya opens bank’s admin login page. He inserts the correct username and password. The system greets Ishaya of successful login. Ishaya clicks on the modify account button. The system shows Ishaya the basic account information with previously entered data (name, email, phone, address). Ishaya changes the email address from ulno@ulno.ulno to ulno.ulno@ulno.ulno. After clicking submit Ishaya sees a confirmation message saying that account data was saved successfully.

7. Admin trying to modify an account but get a verification error.

Ishaya has a bank account with admin permissions. His friend Ulno wants to change the
email address of his account. Ulno asks Ishaya to change it for him. Ishaya opens bank’s admin login page. He inserts the correct username and password. The system greets Ishaya of successful login. Ishaya clicks on the modify account button. The system shows Ishaya the basic account information with previously entered data (name, email, phone, address). Ishaya changes the email address from ulno@ulno.ulno to ulno.ulno@ulno. After clicking submit Ishaya sees an error message saying that the entered email is incorrect.
