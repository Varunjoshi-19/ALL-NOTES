## TO CREATE NEW DOTNET PROJECT WITH MVC ARCHITECTURE : 
1. dotnet new mvc -n testingApplication

## TO RUN THE APP 
1. dotnet clean , build , run 



## FOR HOT RELOAD RUN : 
1. dotnet watch run

## TO GET AUTO SUGGESTION OF JQUERY 
1. npm init -y  : [ROOT-OF-YOUR-PROJECT]
2. npm install jquery @types/jquery --save-dev



## FOR AUTO SQL QUERY  
dotnet tool install --global dotnet-ef
dotnet add package Microsoft.EntityFrameworkCore.Design


## GENEATE THE MIGRATION FILE AND SQL QUERY ACCORDING TO THE ENTITY TABLE 
dotnet ef migrations add migratin-name

## APPLY THE CHANGES TO THE DATABASE
dotnet ef database update

