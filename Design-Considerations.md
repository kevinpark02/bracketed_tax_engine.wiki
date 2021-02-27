## Summary of Design Considerations & Scalability
### User & Client Association & Functions
* A user has many clients, and a client belongs to a user (accountant)
* A user has the ability to create, update, and delete clients, and it allows the user to manage his clients easily
### User & Brackets/Lower Brackets Association Functions
* User has many tax brackets (both upper boundary and lower boundary brackets), and a bracket belongs to a user 
* While tax brackets and rules may apply nationwide, a user should have the ability to edit and tax brackets to manage them easily

## Backend Response 
* Because of the above associations mentioned above, when a single ajax request is made from the frontend to fetch a current user,
```js
export const fetchUser = (userId) => {
    return $.ajax({
        url: `/api/users/${userId}`,
        method: "GET"
    });
};
```
a json response is returned which includes other models associated to the user as designed using the Jbuilder:
```rb
json.partial! 'api/users/user', user: @user

json.clients do 
    @user.clients.each do |client|
        json.set! client.id do
            json.extract! client, :id, :email, :fname, :lname, :income, :accountant_id
        end
    end
end

json.brackets do
    @user.brackets.each do |bracket|
        json.set! bracket.boundary do
            json.extract! bracket, :id, :boundary, :rate, :accountant_id
        end
    end
end

json.lower_brackets do
    @user.lower_brackets.each do |lower_bracket|
        json.set! lower_bracket.lower_boundary do 
            json.extract! lower_bracket, :id, :lower_boundary, :lower_rate, :accountant_id
        end
    end
end
```
## Frontend Logic
* With the data made available from the backend, we have the following:
  * all of user's clients
  * all of user's tax brackets
* Let's use these following rules to go through an example
  * The portion of the income that is less than $10k is untaxed
  * The portion of the income that is less than $20k is taxed at 10%
  * The portion of the income that is less than $50k is taxed at 20%
  * Any portion of the income that is above $50k is taxed at 30%