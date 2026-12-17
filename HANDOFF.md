# Codebase handoff

This document describes the repository as found on 2026-11-02. It does not include local `.env` contents.

## Folder structure

```text
.
├── README.md
├── package.json
├── package-lock.json
├── server.js
└── src
    ├── app.js
    ├── config
    │   └── db.js
    ├── controllers
    │   ├── account.controller.js
    │   ├── auth.controller.js
    │   └── transaction.controller.js
    ├── middleware
    │   └── auth.middleware.js
    ├── models
    │   ├── account.model.js
    │   ├── blackList.model.js
    │   ├── ledger.model.js
    │   ├── transaction.model.js
    │   └── user.model.js
    ├── routes
    │   ├── account.routes.js
    │   ├── auth.routes.js
    │   └── transaction.routes.js
    └── services
        └── email.servise.js
```

`node_modules`, `.git`, and `dist` are excluded. A local `.env` file is present but is not included here.

## Package manifest

Runtime dependencies:

| Package | Version range |
|---|---:|
| `bcryptjs` | `^3.0.3` |
| `cookie-parser` | `^1.4.7` |
| `dotenv` | `^18.0.9` |
| `express` | `^5.3.0` |
| `jsonwebtoken` | `^9.0.3` |
| `mongoose` | `^9.11.4` |
| `nodemailer` | `^10.3.1` |

Scripts:

| Script | Command |
|---|---|
| `test` | `echo "Error: no test specified" && exit 1` |
| `dev` | `npx nodemon server.js` |
| `start` | `node server.js` |

The package is CommonJS (`type: commonjs`).

## Routes

Paths below include the router mount prefix in `src/app.js`. Middleware chains are listed in execution order; controller handlers follow the middleware.

| Method | Path | Middleware chain | Controller |
|---|---|---|---|
| `GET` | `/` | None | Inline handler in `src/app.js`; sends `Ledger Service is up and running` |
| `POST` | `/api/auth/register` | None | `userRegisterController` |
| `POST` | `/api/auth/login` | None | `userLoginController` |
| `POST` | `/api/auth/logout` | None | `userLogOutController` |
| `POST` | `/api/accounts` | `authMiddleware` | `createAccountController` |
| `GET` | `/api/accounts` | `authMiddleware` | `getUserAccountsController` |
| `GET` | `/api/accounts/balance/:accountId` | `authMiddleware` | `getAccountBalanceController` |
| `POST` | `/api/transactions` | `authMiddleware` | `createTransaction` |
| `POST` | `/api/transactions/system/initial-funds` | `authSystemUserMiddleware` | `createInitialFundsTransaction` |

There is no authentication middleware on logout; it reads a token itself if supplied.

## Middleware registration and request setup

`server.js` loads dotenv, imports the app and DB connector, calls `connectToDB()`, then starts listening on `PORT` or `3000`. The connection call is not awaited before the listener starts.

In `src/app.js`, registration order is:

1. `express.json()`
2. `cookieParser()`
3. `GET /` inline health response
4. Router mount `/api/auth`
5. Router mount `/api/accounts`
6. Router mount `/api/transactions`

Route-specific authentication middleware is registered before the route's controller as detailed above. There is no application-wide error-handling middleware in the app setup.

## Mongoose models

All models use Mongoose's default `_id` field. `timestamps: true` adds `createdAt` and `updatedAt` to `User`, `Account`, `Transaction`, and `TokenBlackList`; `Ledger` has no timestamps option.

### `User`

- `email`: `String`, required, trimmed, lowercased, regex-validated, unique.
- `name`: `String`, required.
- `password`: `String`, required, minimum length 6, excluded from query results by default.
- `systemUser`: `Boolean`, defaults to `false`, immutable, excluded from query results by default.
- Indexes: unique index for `email` from the path's `unique` option; default `_id` index.
- Hook: async `pre("save")` hashes a modified password with bcryptjs cost 10.
- Instance method: `comparePassword(password)` calls `bcrypt.compare`.
- No post hooks or statics found.

### `Account`

- `user`: `ObjectId` referencing `User`, required, indexed.
- `status`: `String`, enum `ACTIVE`, `FROZEN`, or `CLOSED`; defaults to `ACTIVE`.
- `currency`: `String`, required; defaults to `INR`.
- Indexes: index on `user`; compound `{ user: 1, status: 1 }`; default `_id` index.
- Instance method: `getBalance()` aggregates ledger entries for this account, sums credits and debits, and returns credits minus debits, or `0` if no aggregate rows result.
- No hooks or statics found.

### `Ledger`

- `account`: `ObjectId` referencing `Account`, required, indexed, immutable.
- `amount`: `Number`, required, immutable.
- `transaction`: `ObjectId` referencing `Transaction`, required, indexed, immutable.
- `type`: `String`, required, enum `CREDIT` or `DEBIT`, immutable.
- Indexes: indexes on `account` and `transaction`; default `_id` index.
- Hooks: `pre` hooks for `findOneAndUpdate`, `updateOne`, `deleteOne`, `remove`, `deleteMany`, `findOneAndReplace`, `findOneAndDelete`, and `updateMany` throw an error to reject modifications/deletions.
- No post hooks, instance methods, or statics found.

### `Transaction`

- `fromAccount`: `ObjectId` referencing `Account`, required, indexed.
- `toAccount`: `ObjectId` referencing `Account`, required, indexed.
- `status`: `String`, enum `PENDING`, `COMPLETED`, `FAILED`, or `REVERSED`; defaults to `PENDING`.
- `amount`: `Number`, required, minimum 0.
- `idempotencyKey`: `String`, required, indexed and unique.
- Indexes: indexes on `fromAccount`, `toAccount`, unique index on `idempotencyKey`, and default `_id` index.
- No hooks, instance methods, or statics found.

### `TokenBlackList`

- `token`: `String`, required, unique.
- Indexes: unique index on `token`; TTL index on `createdAt` with `expireAfterSeconds: 259200` (three days); default `_id` index.
- Timestamps enabled, so the TTL index field is created.
- No hooks, instance methods, or statics found.

`unique` is a MongoDB index declaration rather than a Mongoose validation guarantee.

## Authentication

- Registration reads `email`, `name`, and `password`, checks for an existing email, creates a user (the `pre("save")` hook hashes the password), signs a JWT with `{ userId }` and a three-day expiry, sets a `token` cookie, and returns user identity plus the token. It then awaits a registration email after sending the HTTP response.
- Login looks up the email and explicitly selects `+password`, compares the submitted password using `comparePassword`, then signs and returns the same three-day JWT and sets the `token` cookie.
- Token extraction in the auth middleware is `req.cookies.token || req.headers.authorization?.split(" ")[1]`. It checks the blacklist, calls `jwt.verify` with `JWT_SECRET`, loads the user by decoded `userId`, and assigns the result to `req.user` before calling `next()`. The regular middleware does not explicitly reject a missing/deleted user after lookup.
- The system-user middleware performs the same token/blacklist verification and loads `systemUser` with `.select("+systemUser")`. It returns 403 only if no user document is found; it does not test whether `systemUser.systemUser` is true. It assigns any found user to `req.user`.
- Logout reads the cookie or second Authorization header segment, returns success if no token exists, otherwise clears the cookie and inserts that token into the blacklist. No JWT verification is performed by the logout controller.
- Cookie options are not specified in the shown `res.cookie` / `res.clearCookie` calls.

## Authentication and account ownership

- Public: registration, login, logout, and health check.
- Authenticated by `authMiddleware`: account create/list/balance and ordinary transfer.
- Special auth middleware: initial-funds endpoint. In the current implementation it checks for a user document but does not enforce the `systemUser` boolean, so an ordinary authenticated user can pass this middleware.
- Account creation assigns the current user as owner; account listing filters by `req.user._id`; balance lookup filters by both account ID and user ID.
- The ordinary transfer controller does **not** check that `fromAccount` belongs to `req.user`; it also does not check ownership of the destination account. The system initial-funds controller does not check ownership of the destination account. The system endpoint does select a source account belonging to the authenticated system user.

## Balance and ledger

`Account.getBalance()` computes balance from ledger entries, not a stored balance field. It matches entries for the account, sums `CREDIT` amounts and `DEBIT` amounts separately, then subtracts debits from credits; no matching aggregate yields `0`.

The complete function is reproduced verbatim in the source appendix under `src/models/account.model.js`.

For ordinary transfers, the controller starts a Mongoose session/transaction, creates a `PENDING` transaction, creates a debit ledger row for the sender and a credit ledger row for the destination, marks the transaction `COMPLETED`, then commits. Initial funding performs the same pattern with a debit from an account owned by the system user and a credit to the requested account. Ledger fields are immutable, and model query hooks reject common update/delete operations.

## MongoDB replica set

The README says MongoDB must be configured as a replica set and shows a sample URI containing `replicaSet=rs0`; both transaction endpoints call `mongoose.startSession()` and `session.startTransaction()`. The runtime connector only calls `mongoose.connect(process.env.MONGO_URI)`. Repository contents cannot establish whether the MongoDB instance currently used at runtime is actually a replica set; inspect the deployment and the configured URI to confirm.

## Email service

The email service creates a Gmail SMTP OAuth2 Nodemailer transporter at module load. Registration calls `sendRegistrationEmail` after its response is sent. A successful ordinary transfer calls `sendTransactionEmail` after its database transaction commits. The failure-email helper is defined but is not called by the controllers.

`sendEmail` catches send errors and logs them; it does not rethrow or return a failure status. Consequently, callers treat delivery failure as non-fatal and cannot report it to the request caller. A registration email failure also occurs after the registration response is already sent.

## Environment variable names

Names referenced by the runtime code or setup documentation: `PORT`, `MONGO_URI`, `JWT_SECRET`, `EMAIL_USER`, `CLIENT_ID`, `CLIENT_SECRET`, `REFRESH_TOKEN`. No values are included in this handoff.

## Tests

No test/spec files or test framework configuration are present in the project file list. `npm test` was run and fails with exit code 1, printing `Error: no test specified`; this is the package's placeholder test script, not a test assertion failure.

## Unfinished, TODO, or known broken behavior

- Login's nonexistent-user branch calls `res.status(401).josn(...)` (misspelled `json`), causing a runtime error instead of returning the intended invalid-credentials response.
- No public or internal application route creates a system user. The user schema defaults `systemUser` to false and marks the field immutable, so a system-user record would need to be provisioned outside ordinary registration. Separately, the initial-funds middleware does not check the flag and therefore does not actually restrict this route to such a record.
- Ordinary transfers authorize a token but do not enforce that the sender account belongs to the authenticated user; destination ownership is also unchecked.
- Transfer balance validation occurs before the transaction and has no conditional/atomic debit guard. Concurrent transfers can therefore both pass the same pre-transaction balance check.
- The transaction controller imports `resolve` without using it, and stores the result of ledger `create` calls in variables that are not subsequently used. Ordinary transfer also includes a fixed 100 ms delay between debit and credit creation.
- The transaction catch paths abort and return a generic failure response, but do not persist a `FAILED` transaction; the inserted transaction is part of the aborted transaction.
- The app has no explicit error middleware. Async errors not handled in a controller are left to Express behavior.
- `sendTransactionFailureEmail` is unused. Its HTML failure message says the transaction “was successful,” unlike its text message.
- No TODO/FIXME marker was found in the application source. `npm test` is a placeholder and fails as described above.

## Verbatim source appendix

The following are complete, unmodified contents of all model files, auth middleware, route files, controllers, and the email service.

### `src/models/user.model.js`

```js
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const userSchema = mongoose.Schema({
  email:{
    type:String,
    required:[true,"Email is required for creating a user"],
    trim:true,
    lowercase:true,
    match:[/^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/,"In valid email address"],
    unique:[true,"Email already exists"]
  },
  name:{
    type:String,
    required:[true,"Name is required for creating account"]
  },
  password:{
    type:String,
    required:[true,"Passsword is required for creating account"],
    minlength:[6,"Password should contain more than 6 characters"],
    select: false
  },
  systemUser:{
    type:Boolean,
    default:false,
    immutable:true,
    select:false
  }
},{
  timestamps: true
})

userSchema.pre("save",async function() {
  if(!this.isModified("password")){
    return ;
  }

  const hash = await bcrypt.hash(this.password, 10);
  this.password = hash;
  return ;
})

userSchema.methods.comparePassword = async function(password) {
  return await bcrypt.compare(password,this.password);
}

const userModel = mongoose.model("User",userSchema);

module.exports = userModel;
```

### `src/models/account.model.js`

```js
const mongoose = require('mongoose');
const ledgerModel = require('./ledger.model');

const accountSchema = new mongoose.Schema({
  user:{
    type: mongoose.Schema.Types.ObjectId,
    ref:"User",
    required:[true,"Account must be associated with a user"],
    index:true
  },
  status:{
    type:String,
    enum:{
      values:["ACTIVE","FROZEN","CLOSED"],
      message:"Status can either ACTIVE,FROZEN or CLOSED"
    },
    default:"ACTIVE"
  },
  currency:{
    type:String,
    required:[true,"Currency is required for creating an account"],
    default:"INR"
  }
},
{
  timestamps:true
}
)

accountSchema.index({user:1,status:1});

accountSchema.methods.getBalance = async function () {
  const balanceData = await ledgerModel.aggregate([
    {
      $match:{account:this._id},
    },
    {
      $group:{
        _id:null,
        totalDebit:{
          $sum:{
            $cond:[
              {
                $eq:["$type","DEBIT"],
              },
              "$amount",
              0
            ]
          }
        },
        totalCredit:{
          $sum:{
            $cond:[
              {
                $eq:["$type","CREDIT"],
              },
              "$amount",
              0
            ]
          }
        }
      }
    },
    {
      $project:{
        _id:0,
        balance:{
          $subtract: ["$totalCredit","$totalDebit"]
        }
      }
    }
  ]);

  if(balanceData.length === 0)
    return 0;

  return balanceData[0].balance;
}

const accountModel = mongoose.model("Account",accountSchema);

module.exports = accountModel;
```

### `src/models/ledger.model.js`

```js
const mongoose = require('mongoose');

const ledgerSchema = new mongoose.Schema({
  account:{
    type:mongoose.Schema.Types.ObjectId,
    ref:"Account",
    required:[true,"Ledger must be associated with a account"],
    index:true,
    immutable:true
  },
  amount:{
    type:Number,
    required:[true,"Amount is required for a creating a ledger entry"],
    immutable:true
  },
  transaction:{
    type:mongoose.Schema.Types.ObjectId,
    ref:"Transaction",
    required:[true,"Ledger must be associated with a transaction"],
    index:true,
    immutable:true
  },
  type:{
    type:String,
    enum:{
      values:["CREDIT","DEBIT"],
      message:"Type can be either CREDIT or DEBIT"
    },
    required:[true,"Ledger type is required"],
    immutable:true
  }
});

function preventLedgerModification(){
  throw new Error("Ledger entries are immutable and cannot be modify and deleted");
}

ledgerSchema.pre('findOneAndUpdate',preventLedgerModification);
ledgerSchema.pre('updateOne',preventLedgerModification);
ledgerSchema.pre('deleteOne',preventLedgerModification);
ledgerSchema.pre('remove',preventLedgerModification);
ledgerSchema.pre('deleteMany',preventLedgerModification);
ledgerSchema.pre('findOneAndReplace',preventLedgerModification);
ledgerSchema.pre('findOneAndDelete',preventLedgerModification);
ledgerSchema.pre('updateMany',preventLedgerModification);

const ledgerModel = mongoose.model("Ledger",ledgerSchema);

module.exports = ledgerModel;
```

### `src/models/transaction.model.js`

```js
const mongoose = require("mongoose")

const transactionSchema = new mongoose.Schema({
  fromAccount:{
    type:mongoose.Schema.Types.ObjectId,
    ref:"Account",
    required:[true,"Transaction must be associated with a from account"],
    index:true
  },
  toAccount:{
    type:mongoose.Schema.Types.ObjectId,
    ref:"Account",
    required:[true,"Transaction must be associated with a to account"],
    index:true
  },
  status:{
    type:String,
    enum:{
      values:["PENDING","COMPLETED","FAILED","REVERSED"],
      message: "status can be either PENDING, COMPLETED , FAILED or REVERSED"
    },
    default:"PENDING"
  },
  amount:{
    type:Number,
    required:[true,"Amount is required for creating a transaction"],
    min:[0,"Transaction cannot be negative"]
  },
  idempotencyKey:{
    type:String,
    required:[true,"Idempotency Key is required for creating a transaction"],
    index:true,
    unique:true
  }
},
{
  timestamps:true
});

const transactionModel = mongoose.model("Transaction",transactionSchema);

module.exports = transactionModel
```

### `src/models/blackList.model.js`

```js
const mongoose = require('mongoose');

const tokenBlackListSchema = new mongoose.Schema({
  token:{
    type:String,
    required:[true,"Token is required to blacklist"],
    unique:[true,"Token is already blacklisted"]
  }
},{
  timestamps:true
});

tokenBlackListSchema.index({createdAt:1},{
  expireAfterSeconds:60 * 60 * 24 * 3 // 3 days
});

const  tokenBlackListModel = mongoose.model("TokenBlackList",tokenBlackListSchema);

module.exports = tokenBlackListModel;
```

### `src/middleware/auth.middleware.js`

```js
const tokenBlackListModel = require("../models/blackList.model");
const userModel = require("../models/user.model");
const jwt = require("jsonwebtoken");

async function authMiddleware(req,res,next) {
  const token = req.cookies.token || req.headers.authorization?.split(" ")[1];
  if(!token)
  {
    return res.status(401).json({
      message:"Unauthorized access , token is missing"
    });
  }  

  const isBlackListed = await tokenBlackListModel.findOne({token:token});

  if(isBlackListed)
  {
    return res.status(401).json({
      message:"Unauthorized access,token is invalid"
    })
  }

  try{
    const decoded = jwt.verify(token,process.env.JWT_SECRET);
    const user = await userModel.findById(decoded.userId);
    req.user = user;
    return next();
  }catch(error)
  {
    return res.status(401).json({
      message:"Unauthorized access, token is invalid"
    })
  }
}

async function authSystemUserMiddleware(req,res,next) {
  const token = req.cookies.token || req.headers.authorization?.split(" ")[1];

  if(!token)
  {
    return res.status(401).json({
      message:"Unauthorized access,token is missing"
    })
  }

  const isBlackListed = await tokenBlackListModel.findOne({token:token});

  if(isBlackListed)
  {
    return res.status(401).json({
      message:"Unauthorized access,token is invalid"
    })
  }

  try{
    const decoded = jwt.verify(token, process.env.JWT_SECRET);

    const systemUser = await userModel.findById(decoded.userId).select("+systemUser");

    if(!systemUser)
    {
      return res.status(403).json({
        message:"Forbidden access, not a system user"
      })
    }

    req.user = systemUser;

    return next();

  }
  catch(error)
  {
    console.error("JWT ERROR:", error);

    return res.status(401).json({
      message:"Unauthorized access, token is invalid"
    })
  }
}

module.exports = {
  authMiddleware,
  authSystemUserMiddleware
}
```

### `src/routes/auth.routes.js`

```js
const express = require("express");
const authController = require("../controllers/auth.controller");

const authRouter = express.Router();

/* POST /api/auth/register */
authRouter.post("/register",authController.userRegisterController);

/* POST /api/auth/login */
authRouter.post("/login",authController.userLoginController);

/**
 * POST /api/auth/logout
 */
authRouter.post("/logout",authController.userLogOutController)

module.exports = authRouter;
```

### `src/routes/account.routes.js`

```js
const express = require("express");
const authMiddleware = require("../middleware/auth.middleware");
const accountController = require("../controllers/account.controller");

const accountRouter = express.Router();

/**
 * - POST /api/accounts/
 * - Create a new account
 * - Protected Route
 */

accountRouter.post("/",authMiddleware.authMiddleware,accountController.createAccountController);

/**
 * - GET /api/account/
 * - Get all accounts of the logged-in user
 * - Protected route
 */

accountRouter.get("/",authMiddleware.authMiddleware,accountController.getUserAccountsController);

/**
 * - GET /api/accounts/balance/:accountId
 */

accountRouter.get("/balance/:accountId",authMiddleware.authMiddleware,accountController.getAccountBalanceController);

module.exports = accountRouter;
```

### `src/routes/transaction.routes.js`

```js
const express = require('express');

const transactionRouter = express.Router();
const transactionController = require('../controllers/transaction.controller');
const  authMiddleware = require('../middleware/auth.middleware');

/**
 * - POST /api/transactions/
 * - Create a new transaction
 */

transactionRouter.post("/",authMiddleware.authMiddleware,transactionController.createTransaction);

/**
 * - POST /api/transaction/system/initial-funds
 * - Create initial funds transaction from system user
 */

  transactionRouter.post("/system/initial-funds",authMiddleware.authSystemUserMiddleware,transactionController.createInitialFundsTransaction);

module.exports = transactionRouter;
```

### `src/controllers/auth.controller.js`

```js
const userModel = require('../models/user.model');
const jwt = require('jsonwebtoken');
const emailService = require("../services/email.servise");
const tokenBlackListModel = require("../models/blackList.model");

/** 
* - user register controller
* - POST /api/auth/register
*/

async function userRegisterController(req,res){
  const {email,name,password} = req.body;

  const isExisted = await userModel.findOne({
    email:email
  })

  if(isExisted){
    return res.status(422).json({
      message:"User already exists with email",
      status:"failed"
    })
  }

  const user = await userModel.create({
    email, name, password
  })

  const token = jwt.sign({userId:user._id},process.env.JWT_SECRET,{expiresIn:"3d"});

  res.cookie("token",token);

  res.status(201).json({
    user:{
      _id:user._id,
      email:user.email,
      name:user.name
    },
    token
  });

  await emailService.sendRegistrationEmail(user.email,user.name)

}

/** 
* - user login controller
* - POST /api/auth/login
*/

async function userLoginController(req,res){
  const {email,password} = req.body;

  const user = await userModel.findOne({email:email}).select("+password");
  if(!user)
  {
    return res.status(401).josn({
      message:"Email or password invalid"
    });
  }

  const isValidPassword = await user.comparePassword(password);

  if(!isValidPassword)
  {
    return res.status(401).json({
      message:"Email or passwords is invalid"
    });
  }

  const token = jwt.sign({userId:user._id},process.env.JWT_SECRET, {expiresIn:"3d"});

  res.cookie("token",token);

  res.status(200).json({
    user:{
      _id:user._id,
      email:user.email,
      name:user.name
    },
    token
  });

}

/**
 * - user logout controller
 * - POST /api/auth/logout
 */
async function userLogOutController(req,res) {
  const token = req.cookies.token || req.headers.authorization?.split(" ")[1]

  if(!token)
  {
    return res.status(200).json({
      message:"User already logged out successfully"
    })
  }
  res.clearCookie("token");

  await tokenBlackListModel.create({
    token:token
  });

  return res.status(200).json({
    message:"User logged out successfully"
  });
}



module.exports = {
  userRegisterController,
  userLoginController,
  userLogOutController
}
```

### `src/controllers/account.controller.js`

```js
const accountModel = require("../models/account.model");

async function createAccountController(req,res) {
  const user = req.user;

  const account = await accountModel.create({
    user:user._id,
  })

  res.status(201).json({
    account
  })
}

async function getUserAccountsController(req,res) {
  const accounts = await accountModel.find({ user:req.user._id});

  return res.status(200).json({
    accounts
  })
}

async function getAccountBalanceController(req,res) {
  const {accountId} = req.params;

  const account = await accountModel.findOne({
    _id:accountId,
    user:req.user._id
  });

  if(!account){
    return res.status(404).json({
      message:"Account not found"
    })
  }

  const balance = await account.getBalance();

  res.status(200).json({
    accountId:account._id,
    balance:balance
  })

}

module.exports = {
  createAccountController,
  getUserAccountsController,
  getAccountBalanceController
}
```

### `src/controllers/transaction.controller.js`

```js
const transactionModel = require('../models/transaction.model');
const ledgerModel = require('../models/ledger.model');
const emailService = require('../services/email.servise');
const accountModel = require('../models/account.model');
const userModel = require('../models/user.model');
const mongoose = require('mongoose');
const { resolve } = require('nodemailer/lib/shared/url.js');

/**
 * * - Create a new  transaction
 * - validate request
 * - validate idemptoncy key
 * - check account status
 * - 
 */

async function createTransaction(req,res) {
  /**
   * - Validate request
   */
  const {fromAccount,toAccount,amount,idempotencyKey} = req.body;
  if(!fromAccount || !toAccount || !idempotencyKey || amount<=0)
  {
    return res.status(400).json({
      message:"FromAccount,toAccount,amount and idempotency key is required"
    });
  }
   
  const fromUserAccount = await accountModel.findOne({
    _id:fromAccount
  });
  const toUserAccount = await accountModel.findOne({
    _id:toAccount
  });

  if(!fromUserAccount || !toUserAccount)
  {
    return res.status(400).json({
      message:"Invalid fromAccount or toAccount"
    });
  }

  /**
   * - Validate idempotency key
   */

  const isTransactionAlreadyExists = await transactionModel.findOne({
    idempotencyKey:idempotencyKey
  })

  /**
   * - Check duplicate transaction
   */

  if(isTransactionAlreadyExists)
  {
    if(isTransactionAlreadyExists.status === "COMPLETED")
    {
      return res.status(200).json({
        message:"Transation already processed",
        transaction:isTransactionAlreadyExists
      });
    }
    if(isTransactionAlreadyExists.status === "PENDING")
    {
      return res.status(200).json({
        message:"Transaction is still processing"
      });
    }
    if(isTransactionAlreadyExists.status === 'FAILED')
    {
      return res.status(500).json({
        message:"Transaction failed,please retry"
      });
    }
    if(isTransactionAlreadyExists.status === 'REVERSED')
    {
      return res.status(500).json({
        message:"Transaction was reversed,please retry"
      });
    }
  }

  /**
   * - Validate account status
   */

  if(fromUserAccount.status !== "ACTIVE" || toUserAccount.status !== "ACTIVE")
  {
    return res.status(400).json({
      message:"Both fromAccount and toAccount must be ACTIVE to process transaction"
    });
  }

  /**
 * - Derive sender balance from ledger
 */

  const balance = await fromUserAccount.getBalance();

  if(balance<amount)
  {
    return res.status(400).json({
      message:`Insufficient balance. Current balance is ${balance}, Requested amount is ${amount}`
    });
  }

  /**
   * - Create transaction (PENDING)
   */

  const session = await mongoose.startSession();
  try
  {
     session.startTransaction();

    const [transaction] = await transactionModel.create([{
      fromAccount,
      toAccount,
      amount,
      idempotencyKey,
      status:"PENDING",
    }],{
      session
    })

    const debitLedgerEntry = await ledgerModel.create([{
      account: fromAccount,
      amount:amount,
      transaction: transaction._id,
      type:"DEBIT"
    }],{
      session
    })

    await(()=>{
      return new Promise((resolve)=> setTimeout(resolve,100));      
    })()

    const creditLedgerEntry = await ledgerModel.create([{
      account: toAccount,
      amount:amount,
      transaction:  transaction._id,
      type:"CREDIT"
    }],{
      session
    })

    transaction.status = "COMPLETED";
    await transaction.save({session});

    await session.commitTransaction();

    /**
     * - Send email notification
     */

    await emailService.sendTransactionEmail(
      req.user.email,
      req.user.name,
      amount,
      toAccount
    );

    return res.status(201).json({
      message:"Transaction completed successfully",
      transaction:transaction
    })
  }
  catch(error)
  {
    await session.abortTransaction();
    
    console.error("Transaction failed:",error);

    return res.status(400).json({
      message:"Transaction failed"
    });
  }
  finally{
    session.endSession();
  }
}

async function createInitialFundsTransaction(req,res) {
  const {toAccount,amount,idempotencyKey} = req.body;

  if(!toAccount || amount<=0 || !idempotencyKey)
  {
    return res.status(400).json({
      message:"toAccount , amount and idempotency key are required"
    })
  }

  const existingTransaction = await transactionModel.findOne({
    idempotencyKey
  });

  if (existingTransaction) {
    return res.status(200).json({
        message: "Transaction already processed",
        transaction: existingTransaction
    });
  }

  const toUserAccount = await accountModel.findOne({
    _id:toAccount
  });

  if(!toUserAccount)
  {
    return res.status(400).json({
      message:"Invalid toAccount"
    })
  }

  const fromUserAccount = await accountModel.findOne({
    user:req.user._id
  })

  if(!fromUserAccount)
  {
    return res.status(400).json({
      message:"System user Account not found"
    })
  }

  const session = await mongoose.startSession();
  try{
    session.startTransaction();

    const [transaction] = await transactionModel.create([{
      fromAccount:fromUserAccount._id,
      toAccount,
      amount,
      idempotencyKey,
      status:"PENDING"
    }],{
      session
    })

    const debitLedgerEntry = await ledgerModel.create([{
      account:fromUserAccount._id,
      amount:amount,
      transaction:transaction._id,
      type:"DEBIT"
    }],{
      session
    })

    const creditLedgerEntry = await ledgerModel.create([{
      account:toAccount,
      amount:amount,
      transaction:transaction._id,
      type:"CREDIT"
    }],{
      session
    })

    transaction.status = "COMPLETED";
    await transaction.save({session});

    await session.commitTransaction();

    return res.status(201).json({
      message:"Initial funds transaction completed successfully",
      transaction:transaction
    })

  }
  catch(error)
  {
    await session.abortTransaction();
    
    console.error("Transaction failed:",error);

    return res.status(500).json({
      message:"Transaction failed"
    });
  }
  finally{
    await session.endSession();
  }

}

module.exports = {
  createTransaction,
  createInitialFundsTransaction
}
```

### `src/services/email.servise.js`

```js
const nodemailer = require('nodemailer');

// const transporter = nodemailer.createTransport({
//   host:'smtp.gmail.com',
//   port: 587,
//   secure:false,
//   auth:{
//     type: 'OAuth2',
//     user:process.env.EMAIL_USER,
//     clientId:process.env.CLIENT_ID,
//     clientSecret:process.env.CLIENT_SECRET,
//     refreshToken:process.env.REFRESH_TOKEN,
//   },
// });

const transporter = nodemailer.createTransport({
  host: 'smtp.gmail.com',
  port: 587,
  secure: false,
  family: 4,

  auth: {
    type: 'OAuth2',
    user: process.env.EMAIL_USER,
    clientId: process.env.CLIENT_ID,
    clientSecret: process.env.CLIENT_SECRET,
    refreshToken: process.env.REFRESH_TOKEN
  },

  tls: {
    servername: 'smtp.gmail.com'
  }
});

// transporter.verify((error,success)=>{
//   if(error)
//   {
//     console.log("Error connecting to email server",error);
//   }
//   else
//   {
//     console.log("Email server is ready to send messages");
//   }
// });

const sendEmail = async(to,subject,text,html)=>{
  try{
    const info = await transporter.sendMail({
      from:`"Backend ledger"<${process.env.EMAIL_USER}>`,
      to,
      subject,
      text,
      html
    });

    console.log('Message sent: %s',info.messageId);
    // console.log('Preview URL: %s',nodemailer.getTestMessageUrl(info));
    
  }
  catch (error){
    console.log('Error sending email:',error);
  }
};

async function sendRegistrationEmail(userEmail,name) {
  const subject = 'Welcome to backend ledger';
  const text = `Hello ${name},\n\nThank You for registering at Backend Ledger.We are excited to have you on board!\n\nBest Regards,\nThe Backend Ledger Team `;
  const html = `<p>Hello ${name},</p><p>Thank you for registering at Backend Ledger. Were excited to have you on board!</p><p>Best regards,<br>The Backend Ledger Team</p>`;

  await sendEmail(userEmail, subject, text, html);
}

async function sendTransactionEmail(userEmail,name,amount,toAccount) {
  const subject = 'Transaction Successful!';
  const text = `Hello ${name},\n\nYour transaction of $${amount} to account ${toAccount} was successful`;
  const html = `<p>Hello ${name},</p><p>Your transaction of $${amount} to account ${toAccount} was successful</p>`;

  await sendEmail(userEmail,subject,text,html);
}

async function sendTransactionFailureEmail(userEmail,name,amount,toAccount) {
  const subject = 'Transaction failed!';
  const text = `Hello ${name},\n\nWe regret to inform you that your transaction of $${amount} to account ${toAccount} was failed`;
  const html = `<p>Hello ${name},</p><p>We regret to inform you that your transaction of $${amount} to account ${toAccount} was successful</p>`;

  await sendEmail(userEmail,subject,text,html);  
}

module.exports = {
  transporter,
  sendEmail,
  sendRegistrationEmail,
  sendTransactionEmail,
  sendTransactionFailureEmail
}
```
