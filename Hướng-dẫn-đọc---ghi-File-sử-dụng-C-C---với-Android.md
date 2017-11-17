Sử dụng cấu trúc dự án Android hỗ trợ C/C++
Hàm đọc file của C:
> void writeFile(const char* FilePath, const char *buff, long fileSize)
> {
>     FILE *pFile = fopen(FilePath, "wb");
>     if (pFile == NULL)
>     {
>         return;
>     }
>     fwrite(buff, fileSize, 1, pFile);
>     fclose(pFile);
> }

Hàm ghi file: 
> char* readFile(const char* FilePath, long &fileSize)
> {
>     FILE *pFile = fopen(FilePath, "rb");
>     if (pFile == NULL)
>         return "";
>     fseek(pFile, 0, SEEK_END);
>     fileSize = ftell(pFile);
>     fseek(pFile, 0, SEEK_SET);
>     auto buff = new char[fileSize + 1];
>     fread(buff, 1, fileSize, pFile);
>     fclose(pFile);
>     buff[fileSize] = '\0';
>     return  buff;
> }
Sử dụng gọi hàm kiểm tra:
 > std::string hello = "Hello from C++";

>     char * filePath = "/sdcard/HieuTest";

>     writeFile(filePath, hello.c_str(), hello.length());

>     long size = 0;
>     char* ss = readFile(filePath, size);

>     __android_log_print(ANDROID_LOG_INFO, "HieuLog", "size: %d", size);
>     __android_log_print(ANDROID_LOG_INFO, "HieuLog", "ss: %s", ss);

