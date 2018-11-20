option (service) = "Login";  
option (cpath) = "c";  
option (spath) = "s";  

message CreateRole_C_0 {  
　　required string name=1;  
　　required int32 configId=2;  
　　required bool autoCreate=3;  
}  
message CreateRole_S_0 {  
　　required string name=1;  
　　required int32 configId=2;  
　　required bool autoCreate=3;  
} 
