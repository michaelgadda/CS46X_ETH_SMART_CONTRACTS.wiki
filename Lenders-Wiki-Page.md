# Variable & Function Explanations for our loan contract

## Global Variables
`
contract Lending {
    loan[]  private loans;
    lendee[] private  lendees; 
    lender[] private  lenders; 
`

- The loan array contains all the loans that are created in this smart contract.

- The lendee array contains all the lendees that are created in this smart contract.

- The lender array contains all the lenders that are created in this smart contract.



`
    struct lender {
        address payable lenderAddress;
        uint256[] loanIds; 
    }
`
The lender struct has two attributes:
- lenderAddress: This is the wallet address of the lender
- loanIds: The loans that this user is a lender on. 

`
    struct lendee {
        address payable lendeeAddress;
        uint256[] loanIds; 
    }
`
The lendee struct has two attributes:
- lendeeAddress: This is the wallet address of the lendee.
- loanIds: These are the loans that this user is a lendee on.

`
    struct loan {
        address payable lendee;
        address payable lender;
        uint256 loanId; 
        uint256  loanAmount;
        uint256  loanAmountLeft;
        uint256  totalReceivedAmount;
        uint256  totalInterest;
        uint256  principleLoanPayed;
        uint256  interestPayed;
        uint256  interestRate;
        uint256  loanPeriod;
        uint256  loanInstallmentPeriod;
        uint256  loanStart;
        uint256  loanEnd;
        bool  loanRepaid;
        bool  interestRepaid;
        uint256  lateFee;
        uint256  gracePeriod;
        uint256  defaultAmount;
        uint256  installmentAmount;
        uint256  previousLoanInstallmentDate; 
        uint256  daysBetweenInstallments;
        uint256  interestLeft;
        }
`
The loan struct has many attributes, below is a list with a description:

        - address payable lendee: This is the address of the lendee for this loan
        - address payable lender: This is the address of the lender for this loan
        - uint256 loanId: This is the unique identifier for this loan.
        - uint256  loanAmount: This is the amount of money the loan represents.
        - uint256  loanAmountLeft: This is the amount of the loan that in unpaid.
        - uint256  totalReceivedAmount: This the amount that has been paid and received toward the loan.
        - uint256  totalInterest: This is the starting total amount of interest.
        - uint256  principleLoanPayed: This the amount of the money that has been paid toward the principle loan.
        - uint256  interestPayed: The is the amount of money paid toward the interest.
        - uint256  interestRate: This is the interest rate on the loan.
        - uint256  loanPeriod: This is how long the loan is for (in seconds).
        - uint256  loanInstallmentPeriod: This is how long the lendee has to repay each installment toward the loan.
        - uint256  loanStart: The date the loan is initiated on.
        - uint256  loanEnd: The date the loan will end on, this is the date the loan and its interest should be completely repaid.
        - bool  loanRepaid: A boolean value telling us if the loan has been completely repaid.
        - bool  interestRepaid: A boolean value telling us if the interest has been completely repaid.
        - uint256  lateFee: This is a set amount at the start of the loan that is a late fee if the lendee is late on their installment.
        - uint256  gracePeriod: A given amount of time on an installment before the loan is considered default.
        - uint256  defaultAmount - deprecated
        - uint256  installmentAmount: The amount of money required to be paid at each installment by the lendee.
        - uint256  previousLoanInstallmentDate: The date that the last installment was due.
        - uint256  daysBetweenInstallments: The given amount of time the lender wants to have between installments.
        - uint256  interestLeft: The amount of interest that is unpaid. 



    - uint nextLoanId: This variable simply keeps track of the next loanId as a unique identifier.
    - address public owner: This represents the owner of of the smart contract.
    - bool private lenderDeposit: This represents the state of the contract is ready for the lender to deposit money.
    - bool private lenderWithdrawal: This represents the state of the contract is ready for the lender to withdrawal money from the contract.
    - bool private lendeeDeposit: This represents the the state of the contract is ready for the lendee to deposit money to the smart contract (repay). 
    - bool private lendeeWithdrawal: This represents the state of the contract is ready for the lendee to withdrawal money from the contract.