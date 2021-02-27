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
  * Rules:
    * The portion of the income that is less than $10k is untaxed
    * The portion of the income that is less than $20k is taxed at 10%
    * The portion of the income that is less than $50k is taxed at 20%
    * Any portion of the income that is above $50k is taxed at 30%
  * Income: $60,000
* Here is the code snippet that calculates how much tax a client has to pay:
```js
taxCalc(brackets, lowerBracket, income) {
        // brackets = [ {id: 1, boundary: 10000, rate: 0 }, 
        //              {id: 2, boundary: 20000, rate: 10},
        //              {id: 3, boundary: 50000, rate: 20}
                      ]
        // lowerBracket = [{id: 1, lower_boundary: 50000, lower_rate: 30}]
        // income = 60000

        let tax = 0;
        let incomeTrack = income;

        // If a client has been created, but there are no brackets to calculate tax, the code returns $0 and an error message

        if (brackets.length === 0) {
            return tax;
        }

        // Iterate through the brackets array
        // In this logic, we take the incomeTrack and see if there is enough for to reach the next higher tax bracket.
        // If it is able to reach, the difference between one bracket to another is taxed at a rate specified.
        // If there is not enough in the incomeTrack to reach the next tax bracket, the rest of incomeTrack is taxed at a specified rate, 
           and is returned. Therefore, the for loop may end, without going through the entire array.

        for(let i = 0; i < brackets.length; i++){
            if (i === 0) {
                if (incomeTrack - brackets[i].boundary >= 0) {
                    tax += brackets[i].boundary * (brackets[i].rate / 100)
                    incomeTrack -= brackets[i].boundary
                } else {
                    tax += incomeTrack * (brackets[i].rate / 100)
                    incomeTrack -= incomeTrack
                    return tax
                }
            } else {
                if (incomeTrack >= brackets[i].boundary - brackets[i-1].boundary) {
                    tax += (brackets[i].boundary - brackets[i-1].boundary) * (brackets[i].rate / 100)
                    incomeTrack -= (brackets[i].boundary - brackets[i-1].boundary)
                } else {
                    tax += incomeTrack * (brackets[i].rate / 100)
                    incomeTrack -= incomeTrack
                    return tax
                }
            }
        }

        // After going through the brackets array, if the incomeTrack has not reached 0, then tax the rest of the amount
        // at the rate specified in the lowerBracket, and return the updated tax amount. 
        // If the incomeTrack is already at 0, just return the tax amount calculated. 

        if (incomeTrack > 0) {
            tax += incomeTrack * (lowerBracket[0].lower_rate / 100)
            incomeTrack -= incomeTrack
            return tax
        } else {
            return tax
        }
    }
```
## Scalability
* Even with 1 billion clients and 50 brackets to manage, this application can still be used.
* Each bracket object has a key of its boundary value, rather than its id. This ensures the tax brackets to be populated in an ascending order, and the frontend logic described above will work. Even if a user creates a tax bracket with the boundary that is between two existing brackets, it does not pose a problem to the existing logic.

* Here is a bracket slice of sate in the frontend:

```js
        brackets: {
            10000: {
                id: 1,
                boundary: 10000,
                rate: 0,
                accountantId: 1
            },
            20000: {
                id: 2,
                boundary: 20000,
                rate: 10,
                accountantId: 1
            },
            50000: {
                id: 3,
                boundary: 50000,
                rate: 20,
                accountantId: 1
            },
```
* The run time for calculating tax is O(n), n being the number of tax brackets in the system.
