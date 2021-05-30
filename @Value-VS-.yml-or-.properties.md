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

위 코드를 보면 @Value("AKIASMHMW5M2RB6R6NFB")로 access key를 다이렉트로 넣어놓았다. 레포지토리가 private면 상관은 없겠지만 public 상태에는 여러 사람들이 볼 수 있기 때문에 @Value처럼 다 보이게 해놓으면 위험성이 있다. 그래서 .yml or .properties 파일을 따로 만들어서 s3 속성 값들을 넣어서 적용 시키고 gitignore로 깃허브에 올리면 안된다. 
현재는 @Value로 적용시켜 놓았지만 모두에게 노출 위험성이 있기 때문에 다음 프로젝트에서는 파일을 따로 만들어서 속성을 적용시켜야겠다.