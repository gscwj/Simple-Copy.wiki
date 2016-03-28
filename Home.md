### Welcome to the Simple-Copy wiki!
## The following is a core code in my program, this function is used for dealing with multiple file copying
# //CpfileTodir  

`int CpfileTodir(int argc, char *argv[]){`  
        `    int dirflag=0,infoflag=0;`  
        `    int i,j;`  
        `    int startino,endino;`  
        `    char dst[256];`  
        `   if(*(argv[argc-1]+strlen(argv[argc-1])-1)!='/'){`  
                `   fprintf(stderr,"the component is error!\n");`  
                `   return -1;`  
        `    }`  
        `    else{`
                `    if(!strcmp(argv[1],"-v"))`
                        `     infoflag=1;`
                `    if(infoflag)`
                `    {`
                        `    startino=2;`
                `    //      printf("startino=%d\n",startino);`
                `    }`
                `    else`
                        `    startino=1;`
                `    endino=argc-1;`
                `    for(i=startino;i<endino;i++){`
                        `    //*******`
                        `    strcpy(dst,argv[endino]);`
                        `    strcpy(dst,strcat(dst,argv[i]));`
                        `    //+++++++++++++`
                        `    for(j=0;j<3;j++){`
                                `    if(OpenFile(argv[startino],dst)==-1){`
                                        `    fprintf(stderr,"OpenFile is error is there!\n");`
                                        `    return -1;`
                                `    }`
                        `    }`
                        `    if(CpfileTofile(src_fd,dst_fd,argv,infoflag,i)==-1){`
                                `    fprintf(stderr,"CpfileTofile is error\n");`
                                `    return -1;`
                        `    }`
                `    }`
        `    }`
        `    return 0;`
`    }`
