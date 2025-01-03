## Initial Commit
This list was retrospectively created just for documentation purposes:
- [x] create .proto files with GetTodo request and response messages
- [x] generate protobuf grpc files for golang
- [x] spin up local grpc server with mock GetTodo endpoint
- [x] use Postman to make sure GetTodo endpoint works
- [x] build CLI that test GetTodo endpoint

## CI/CD
- [ ] Create a PR-triggered GitHub workflow that must pass all tests before merging
- [ ] Create AWS ECR repo to store deployment builds
    - or maybe try [S3 & EB](https://aws.amazon.com/blogs/dotnet/deploy-to-elastic-beanstalk-environment-with-github-actions/)
- [ ] Create AWS EC2 instance to host staging deployment
- [ ] Update CLI to accept a `stage` flag
- [ ] Update CLI to create a staging client
- [ ] Configure CloudWatch to receive logs from todo service
- [ ] Update GetTodo endpoint to log success and error messages
- [ ] Update GitHub workflow to build and deploy to staging
- [ ] Deploy and manually test GetTodo endpoint with CLI
- [ ] Write integration test to confirm CLI can request staging GetTodo
- [ ] Create AWS EC2 instance to host prod deployment
- [ ] Update CLI to create a prod client
- [ ] Update GitHub workflow to deploy to prod with manual approval
- [ ] Deploy and manually test GetTodo endpoint with CLI

## Database
- [ ] Create DynamoDB staging database
- [ ] Create DynamoDB interface and a mock interface
- [ ] Inject a couple sample tasks into staging database
- [ ] Update API GetTodo endpoint to call DDB interface
- [ ] Update integration test for this new GetTodo implementation

## User Flows
Implement code, unit tests, and integration tests for each of the following user flows:

- [ ] User creates account
- [ ] User creates tasks/events
- [ ] User reads tasks/events
- [ ] User updates tasks/events
- [ ] User deletes tasks/events
- [ ] User requests todo list suggestion
- [ ] User reads settings
- [ ] User updates settings
- [ ] User deletes account
