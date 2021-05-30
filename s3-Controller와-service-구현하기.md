### BoardController.java

```java
@PostMapping("/api/boards")
    public Boards createBoards(HttpServletRequest req,
                               @RequestParam(value = "files", required = false) List<MultipartFile> files,
                               @RequestParam("title") String title,
                               @RequestParam("contents") String contents,
                               @RequestParam("price") String price)
    {
        try
        {
            System.out.println(req.getRequestURL());

            String username = (String)req.getAttribute("username");

            BoardsRequestDto boardsRequestDto = new BoardsRequestDto();
            boardsRequestDto.setTitle(title);
            boardsRequestDto.setContents(contents);
            boardsRequestDto.setPrice(price);
            boardsRequestDto.setUsername(username);
            System.out.println("username = " + username);

            String IMAGEPATH = "src/main/resources/static/images/boards/";

            if (files == null)
            {
                boardsRequestDto.setImgFilePath("");
                Boards boards = new Boards(boardsRequestDto);
                return boardsRepository.save(boards);
            }
            else{
                MultipartFile multipartFile = files.get(0);
                String fileName = multipartFile.getOriginalFilename();

//                String dateTimeFileName = boardsService.getFullPath(fileName, IMAGEPATH);
//
//                File targetFile = new File(IMAGEPATH, dateTimeFileName);
//
//                InputStream fileStream = multipartFile.getInputStream();
//                FileUtils.copyInputStreamToFile(fileStream, targetFile);
//
//                String pre_Path = "static/images/boards/";

                String url = s3Service.upload(multipartFile);

                System.out.println("url = " + url);
                boardsRequestDto.setImgFilePath(url);
                Boards boards = new Boards(boardsRequestDto);
                System.out.println(boardsRequestDto);

                return boardsRepository.save(boards);
            }

        }
        catch (Exception e){
            System.out.println(e);
            return null;
        }
    }
```



### S3Service.java

```java
@Service
@NoArgsConstructor
public class S3Service {
    private AmazonS3 s3Client;

//    @Value("${cloud.aws.credentials.accessKey}")
    @Value("AKIASMHMW5M2RB6R6NFB")
//    @Value("AKIAWXMOLSDH2F7RUZUH")
    private String accessKey;

    @Value("rmXhmQbSZUoNDs+e4RbkBiLdws4PFTErfPs9I7/k")
//    @Value("7Mf00O8OIM1avgIl+7Zv6f35GRoYORryiB+A5+Ex")
    private String secretKey;

    @Value("clonedanggeon")
//    @Value("clonefront")
    private String bucket;

    @Value("ap-northeast-2")
    private String region;

    @PostConstruct
    public void setS3Client() {
        AWSCredentials credentials = new BasicAWSCredentials(this.accessKey, this.secretKey);

        s3Client = AmazonS3ClientBuilder.standard()
                .withCredentials(new AWSStaticCredentialsProvider(credentials))
                .withRegion(this.region)
                .build();
    }

    public String upload(MultipartFile file) throws IOException {
        String fileName = file.getOriginalFilename().replace(" ","");
        Date date_now = new Date(System.currentTimeMillis()); // 현재시간을 가져와 Date형으로 저장한다
        SimpleDateFormat fourteen_format = new SimpleDateFormat("yyyyMMddHHmmss");
        System.out.println(fourteen_format.format(date_now)); // 14자리 포멧으로 출력한다
        fileName = fourteen_format.format(date_now) + fileName;
        System.out.println(fileName);

        s3Client.putObject(new PutObjectRequest(bucket, fileName, file.getInputStream(), null)
                .withCannedAcl(CannedAccessControlList.PublicRead));
        return s3Client.getUrl(bucket, fileName).toString();
    }
}
```


