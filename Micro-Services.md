## formloco Micro Services
Micro services are NodeJS/Express middleware, each one has its own server file named for the area of focus, and each server runs on its own port. Each port is referenced by a URL name on the NGINX reverse proxy server. Each URL name has a matching entry in the production environment Angular frontend.

Here is the formloco production environment file with the `pinKeySecret` masked.

```
export const environment = {
  production: true,
  authUrl:      'https://bluerockmicro.com/auth/',
  userUrl:      'https://bluerockmicro.com/user/',
  shareUrl:     'https://bluerockmicro.com/share/',
  syncUrl:      'https://bluerockmicro.com/sync/',
  apiUrl:       'https://bluerockmicro.com/api/',
  formUrl:      'https://bluerockmicro.com/form/',
  fileUrl:      'https://bluerockmicro.com/file/',
  emailUrl:     'https://bluerockmicro.com/email/',
  connectorUrl: 'https://bluerockmicro.com/connector/',
  swaggerUrl:   'https://bluerockmicro.com/api/docs/',
  staticUrl:    'https://bluerockmicro.com/static/',
  linkUrl:      'https://form369.formloco.com/',
  templateUrl:  'https://bluerockmicro.com/template/',
  
  
  redirectForgotPasswordUrl:  'https://form369.formloco.com/O451fd2702f54a00b1007f6e80b32e45',
  pinKeySecret: 'supersecret'

}

The micro-services folder contains the following files and folders.

.env - hidden environment file that contains the database host, port and credentials
api – CRUD for tenant data
auth – sign up, login and temporary token services
connector – CRUD services for connector settings and configuration
email – sign up, forgot password and sharing email services via Mail Gun
file – tenant static file CRUD services
form – tenant and template forms json form CRUD services
http-server - tenant static file storage and hosting
swagger – serves swagger documents for form CRUD operations
user – CRUD services for user
share – CRUD services for share
sync – CRUD services for sync
Here is an example of the micro services running.



Micro Services Anatomy
Each micro service follows the same design pattern. Here are the main elements.

server – starts node server listening on the configured port
routes – router endpoints consumed by frontend
controllers – directs route data and messaging from routes to services
services – controller data is directed to a related database method or processed within the service, as is the case of mail services
db – database connectivity and CRUD methods
Server

/**
 * purpose: CRUD for tenant data
 */
const dotenv = require('dotenv')
const express = require('express')
const bodyParser = require('body-parser')
const routes = require('./routes')
const cors = require('cors')
const app = express()

let envPath = process.cwd()
envPath = envPath.slice(0,envPath.length-4)+'/.env'

dotenv.config({ path: envPath })

const PORT = process.env.PORT
const SECRET = process.env.SECRET

app.use(bodyParser.json({ limit: '50mb' }))
app.use(bodyParser.urlencoded({ limit: '50mb', extended: true }))

let corsOptions = {
  origin: '*',
  optionsSuccessStatus: 200 
}
app.use(cors(corsOptions))
  
app.use(routes)
 
app.listen(9003, () => console.log('form app listening on port 9003!'))
 
module.exports = {
  app
}
Routes

const express = require('express') 
const VerifyToken = require('../../helper')

const { readData, createData, updateData, deleteData } = require('../controllers/dataCtrl')

const router = express.Router()
 
//data
router.get('/:tenant_id/:form_id', VerifyToken, readData)

router.post('/', VerifyToken, createData)

router.put('/', VerifyToken, updateData)

router.delete('/', VerifyToken, deleteData)

module.exports = router
Controller

const { dataRead, dataCreate, dataUpdate, dataDelete } = require('../services/dataService')

const readData = async(req, res) => {
  try{
    let data = await dataRead(req.params.tenant_id, req.params.form_id)
    res.status(201).json(data)
  }catch(e){
    console.log(e.message)
    res.sendStatus(500)
  }
}

const createData = async(req, res) => {
  try{
    let data = await dataCreate(req.body)
    res.status(201).json(data)
  }catch(e){
    console.log(e.message)
    res.sendStatus(500)
  }
}

const updateData = async(req, res) => {
  try{
    await dataUpdate(req.body)
    res.status(201).json({"message": "Subscription Updated"})
  }catch(e){
    console.log(e.message)
    res.sendStatus(500)
  }
}

const deleteData = async(req, res) => {
  try{
    await dataDelete(req.body)
    res.status(201).json({"message": "Subscription Updated"})
  }catch(e){
    console.log(e.message)
    res.sendStatus(500)
  }
}

module.exports = {
  readData, createData, updateData, deleteData
}

Service

const { dataReadSQL, dataCreateSQL, dataUpddateSQL, dataDeleteSQL } = require('../db/dataDB')

const dataRead = async(tenant_id, form_id) => {
  try {
    let data = await dataReadSQL(tenant_id, form_id)
    return data
  } catch(e) {
    throw new Error(e.message)
  }
}

const dataCreate = async(data) => {
  try {
    await dataCreateSQL(data)
    return data
  } catch(e) {
    throw new Error(e.message)
  }
}

const dataUpdate = async(data) => {
  try {
    await dataUpdateSQL(data)
  } catch(e) {
    throw new Error(e.message)
  }
}

const dataDelete = async(data) => {
  try {
    await dataDeleteSQL(data)
  } catch(e) {
    throw new Error(e.message)
  }
}

module.exports = {
  dataRead, dataCreate, dataUpdate, dataDelete
}

Database

let envPath = process.cwd()
envPath = envPath.slice(0, envPath.length - 4) + '/.env'
const dotenv = require('dotenv')
dotenv.config({ path: envPath })

const moment = require('moment');

const { Pool } = require('pg')

const pool = new Pool({
  user: process.env.DBUSER,
  host: process.env.HOST,
  database: '',
  password: process.env.PASSWORD,
  port: process.env.PORT
})

const dataReadSQL = async (tenant_id, form_id) => {
  pool.options.database = tenant_id
  let client = await pool.connect()

  let data = []
  let tableExist = await client.query(`SELECT EXISTS (SELECT FROM pg_tables WHERE schemaname = 'public' AND tablename  = '` + form_id + `')`)

  if (tableExist.rows[0].exists) {
    let res = await client.query(`SELECT * FROM "` + form_id + `"`)
    data = res.rows
  }

  return data
}

const dataCreateSQL = async (dataObj) => {
  pool.options.database = dataObj["user"]["tenant_id"]
  let client = await pool.connect()
  let obj = ``

  if (dataObj.data !== undefined) {
    dataObj.data.forEach(element => {
      obj = obj + `'` + element + `',`
    })
    obj = obj.slice(0, -1)
  }
  else obj = `'`+dataObj["user"]["email"]+`'`+','+`'`+moment().format('YYYYMMDD, h:mm:ss')+`'`;
    
  let tableExist = await client.query(`SELECT EXISTS (SELECT FROM pg_tables WHERE schemaname = 'public' AND tablename  = '` + dataObj["formObj"]["form_id"] + `')`)

  // create data table
  if (!tableExist.rows[0].exists) {
    
    let formJSON = JSON.stringify(dataObj["formObj"]["form"])
    let columns = dataObj["formObj"]["form"]["columns"].replace(/`/g, "'")

    let user_created = {
      email: dataObj["user"]["email"],
      date_created: new Date()
    }
    let userCreated = JSON.stringify(user_created)

    await client.query(`INSERT INTO form(form_id, form, pin, tenant_id, is_published, is_data, user_created) VALUES ( '` + dataObj["formObj"]["form_id"] + `', '` + formJSON + `', '` + dataObj["formObj"]["pin"] + `', '` + dataObj["user"]["tenant_id"] + `', ` + dataObj["formObj"]["is_published"] + `, ` + dataObj["formObj"]["is_data"] + `, '` + userCreated + `')`)

    await client.query(`CREATE SEQUENCE IF NOT EXISTS id_seq`)

    await client.query(`CREATE TABLE IF NOT EXISTS "` + dataObj["formObj"]["form_id"] + `" (` + columns + `)`)
  }
  
  await client.query(`INSERT INTO "` + dataObj["formObj"]["form_id"] + `" (` + dataObj["columns"] + `) VALUES (` + obj + `)`)

  await client.query(`UPDATE form SET is_data = true WHERE form_id = '` + dataObj["formObj"]["form_id"] + `'`)

  let currentForm = await client.query(`SELECT * FROM form WHERE form_id = '` + dataObj["formObj"]["form_id"] + `'`)

  client.release()

  return currentForm.rows[0]
}

const dataUpdateSQL = async (data) => {
  /** not required at this time */
  pool.options.database = data["tenant_id"]
  let client = await pool.connect()

  return await client.query(`UPDATE ` + data["table_name"] + ` SET ` + data["params"] + `WHERE id = ` + data["id"])

  client.release()
}

const dataDeleteSQL = async (data) => {
  pool.options.database = data["tenant_id"]
  let client = await pool.connect()

  await client.query(`UPDATE` + data["tableName"] + `SET date_archived = ` + data["date_archived"] + `, user_archive = ` + data["user_archive"] + ` WHERE id = ` + data["id"])

  client.release()
}

module.exports = {
  dataReadSQL, dataCreateSQL, dataUpdateSQL, dataDeleteSQL
}
```

### Install and Configure

It is suggested to use PM2 to manage the micro services.

`git clone https://github.com/formloco/micro-services.git`

run `npm install`

`install PM2` and start each micro service in their respective directory.