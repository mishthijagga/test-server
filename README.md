const express=require("express");
const {handleGetAllUsers} = require("../Controllers/user");
const router=express.Router();


// ROUTES

router.get("/",async(req,res)=>{
//USING MONGODB DATA
const allDbUsers= await User.find({});
const html=`
    // <ul>
    // ${allDbUsers.map(user=>`<li>${user.firstName} - ${user.email}</li>`).join("")}
    // </ul>
    // `;
    res.send(html);


    // THIS ALL IS DONE BY USING MOCK.JSON DATA

    // const html=`
    // <ul>
    // ${users.map(user=>`<li>${user.first_name}</li>`).join("")}
    // </ul>
    // `;
    // res.send(html);

})

// app.get("/api/users",(req,res)=>{
//     return res.json(users);
// })

// app.get("/api/users:id",(req,res)=>{
//     const id= Number(req.params.id);
//     const user=users.find((user)=>user.id===id);
//     return res.json(user);
// });
// app.listen(PORT,()=> console.log(`server started at port ${PORT}`));


// -------------------- OR----------------------------------------
// app.get("/", (req, res) => {
//     res.send("SERVER IS WORKING");
// });

router.route("/")
.get(async(req,res)=>{
    //USING MONGODB
    const allDbUsers=await User.find({});
    res.setHeader("X-myName","jagga");  
    return res.json(allDbUsers);




    //USING EXPRESS
    // HEADERS
    //ALWAYS ADD 'X' to the custom header
    // res.setHeader('X-myName','jagga');  
    // console.log(req.headers);
    // return res.status(201).json(users);
});

router.post("/",async(req,res)=>{
    // TO DO: CREATE NEW USER
    const body=req.body;
    // STATUS CODE
    if(!body || !body.first_name || !body.last_name || !body.email || !body.job_title){
        return res.status(400).json({msg: "All fields are required"});
    }
    // users.push({...body,id:users.length+1});
    // fs.writeFile("./MOCK_DATA.json",JSON.stringify(users),(err,data)=>{
    //         return res.json({status : "success",id:users.length});
    // })
    // INSTEAD OF 'USER.PUSH' , WE ARE USING MONGODB
    const result= await User.create({
        firstName:body.first_name,
        lastName:body.last_name,
        email:body.email,
        jobTitle:body.job_title
     });
     console.log("result:", result);
     return res.status(201).json({msg:"successfully created"});
});

router.route("/:id")
.get(async(req,res)=>{
    // USING EXPRESS
    // const id= Number(req.params.id);

    //AND using MONGODB
    const user=await User.findById(req.params.id);


    // const user=users.find((user)=>user.id===id);
    // if(!user){
    //     return res.status(404).json({error:"user not found"});
    // }
    return res.json(user);
})
.patch(async(req,res)=>{
    // USING MONGODB
    await User.findByIdAndUpdate(req.params.id,{lastName:"changed"});
    return res.json({status:"success"});

    // USING EXPRESS

//     const id=Number(req.params.id);
//     const body=req.body;
//         console.log(req.body);

//     const user=users.find((user)=>user.id===id);

//     if(!user){
//         return res.json("user not found")
//     }
//     // 4️⃣ update user fields
// Object.assign(user,body);

// fs.writeFile("./MOCK_DATA.json",JSON.stringify(users),(err)=>{
//     return res.json({status:"user updated successfully",user});
// })
})
.delete(async(req,res)=>{
    // USING MONGODB
    await User.findByIdAndDelete(req.params.id);
     return res.json({status:"user deleted successfully"});


    // USING EXPRESS
    // delete user with id xyz
    // const id=Number(req.params.id);
    // const updatedUsers=users.filter((user)=> user.id!==id);
    // fs.writeFile("./MOCK_DATA.json",JSON.stringify(updatedUsers),(err)=>{
    //     users.length=0;
    //     users.push(...updatedUsers);
    //     return res.json({status:"user deleted successfully"});

    // });

});

module.exports=router;