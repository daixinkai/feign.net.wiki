```csharp
                options.FeignClientPipeline.Authorization(proxy =>
                {
                    return ("global", "asdasd");
                });

                options.FeignClientPipeline.Service("serviceId").UseBuildingRequest(context =>
                {
                    IFallbackFeignClient<object> fallbackFeignClient = context.FeignClient as IFallbackFeignClient<object>;
                    object fallback = fallbackFeignClient?.Fallback;
                    return Task.CompletedTask;
                });

                options.FeignClientPipeline.UseSendingRequest(context =>
                {
                    context.Terminate();  // 终止请求
                    return Task.CompletedTask;
                });

                options.FeignClientPipeline.UseFallbackRequest(context =>
                {
                    //服务发生降级时触发
                    object fallbackService = context.Fallback;
                    context.Terminate();//终止降级操作
                    return Task.CompletedTask;
                });

                options.FeignClientPipeline.UseInitializing(context =>
                {
                    //服务初始化时触发
                });

                options.FeignClientPipeline.UseDisposing(context =>
                {
                    //服务释放时触发
                });

                //添加授权
                options.FeignClientPipeline.Service("yun-platform-service-provider").Authorization(proxy =>
                {
                    return ("service", "asdasd");
                });

                options.FeignClientPipeline.Service("yun-platform-service-provider").ReceivingResponse += (sender, e) =>
                {

                };

                //成功获取响应时触发,可以自己设置返回的Result
                options.FeignClientPipeline.ReceivingResponse += (sender, e) =>
                {
                    if (!typeof(QueryResult).IsAssignableFrom(e.ResultType))
                    {
                        return;
                    }
                    if (e.ResultType == typeof(QueryResult))
                    {
                        e.Result = new QueryResult()
                        {
                            StatusCode = e.ResponseMessage.StatusCode
                        };
                        return;
                    }

                    if (e.ResultType.IsGenericType && e.ResultType.GetGenericTypeDefinition() == typeof(QueryResult<>))
                    {
                        QueryResult queryResult;
                        if (e.ResponseMessage.IsSuccessStatusCode)
                        {
                            string json = e.ResponseMessage.Content.ReadAsStringAsync().Result;
                            object data = Newtonsoft.Json.JsonConvert.DeserializeObject(json, e.ResultType.GetGenericArguments()[0]);
                            var constructor = e.ResultType.GetConstructor(new Type[] { typeof(object) });
                            queryResult = (QueryResult)constructor.Invoke(new object[] { data });
                        }
                        else
                        {
                            queryResult = (QueryResult)e.ResultType.GetConstructor(Type.EmptyTypes).Invoke(new object[0]);
                        }
                        queryResult.StatusCode = e.ResponseMessage.StatusCode;
                        e.Result = queryResult;
                    }

                };

                options.FeignClientPipeline.CancelRequest += (sender, e) =>
                {
                    e.CancellationToken.Register((state) =>
                    {

                    }, sender);
                };
                options.FeignClientPipeline.ErrorRequest += (sender, e) =>
                {
                    Exception exception = e.Exception;
                    //e.ExceptionHandled = true;
                };
```