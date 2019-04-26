Controllers should not have any business logic baked in. complicated controller/routing logic should be declined in the code review prior to merge. developer should be asked to refactor.

bad:
router.get('/', (res,req,next)=>{

var data = someOrmModel.find(id);
var data2 = someOrmModel2.find(id);
if(data!=null){

   if(data.property>data2.property){
      if(currentDate>data.createdAt){
      //presentation logic or send request here//
}
}


}

});

above needs to be refactorred to a service that does that one thing.

better:
router.get('/', (res,req,next)=>{

var dataService = new service();
res.render('view',dataService.GetLatestData());
}

});

Why do this?

Separation of concerns. We seperate business logic from data presentation and controller that is supposed to just MAP/assign that data to a view. 

 
why else?

Data can be swapped. Because it is more decoupled from view/controller (especially with typescrip interface feature)


public class service{
  getLatestData(){

var data = someOrmModel.find(id);
var data2 = someOrmModel2.find(id);
if(data!=null){

   if(data.property>data2.property){
      if(currentDate>data.createdAt){
     return data;
}
}
}