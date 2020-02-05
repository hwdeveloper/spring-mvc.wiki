Spring MVC中每个控制器中可以定义多个请求处理方法，我们把这种请求处理方法简称为Action，每个请求处理方法可以有多个不同的参数，以及一个多种类型的返回结果。

### 一，Action参数类型

#### 1，自动参数映射

##### （1）基本数据类型

方法的参数可以是任意基本数据类型，如果方法参数名与http中请求的参数名称相同时会进行自动映射

```
    @RequestMapping("/action11")
    public String action11(Model model, int id, String name) {
        model.addAttribute("message", "name=" + name + ",id=" + id);
        return "stu/index";
    }
```

##### （2）自定义数据类型

自定义的POJO对象，Spring MVC会通过反射把请中的参数设置到对象中，转换类型

```
 // 自动参数映射自定义数据类型
    @RequestMapping("/action12")
    public String action12(Model model, Product product) {
        model.addAttribute("message", product);
        return "stu/index";
    }
```

##### （3）复杂数据类型

复杂数据类型指的是一个自定义类型中还包含另外一个对象类型

```
  // 自动参数映射复杂数据类型
    @RequestMapping("/action13")
    public String action13(Model model, User user) {
        model.addAttribute("message", user.getUsername() + "," + user.getProduct().getName());
        return "foo/index";
    }
```

前端提交代码：

```
<form method="post" action="foo/action02">
     username:<input name="username" /><br/>
     pdctname:<input name="product.name" /><br/>
    <button>提交</button>
</form>
```

##### （4）数组

提交时使用param1=aaa&param1=bbb&param1=3，接收时使用String param1[] 这种参数既可以获取数组的值

```
    //3.自动参数映射数组数据类型
    @RequestMapping("/act14")
    public String act14(Model model,Integer[] id){
        model.addAttribute("msg",Arrays.toString(id));
        return "hi";
    }
```

#### 2,RequestParam参数绑定

简单的参数可以使用上一节中讲过的自动参数映射，复杂一些的需使用@RequestParam完成，虽然自动参数映射很方便，但有些细节是不能处理的，如参数是否为必须参数，名称没有办法指定，参数的默认值就没有有办法做到了。如果使用@RequestParam可以实现请求参数绑定，Spring MVC会自动查找请求中的参数转类型并将与参数进行绑定。

##### （1）基本数据类型绑定与注解属性

```
@Controller
@RequestMapping("/foo")
public class FooController {
    @RequestMapping("/action1")
    public String action1(Model model, @RequestParam(required = false, defaultValue = "99") int id) {
        model.addAttribute("message", id);
        return "foo/index";
    }
}
```

@RequestParam共有4个注解属性，required属性表示是否为必须，默认值为true，如果请求中没有指定的参数会报异常；defaultValue用于设置参数的默认值，如果不指定值则使用默认值，只能是String类型的。name与value互为别名关系用于指定参数名称。

![](https://images2015.cnblogs.com/blog/63651/201607/63651-20160712135743154-467601880.png)

##### （2）List与数组绑定基本数据类型

```
    // List与数组绑定基本数据类型
    @RequestMapping("/action11")
    public String action11(Model model, @RequestParam("id") List<Integer> ids) {
        model.addAttribute("message", Arrays.deepToString(ids.toArray()));
        return "bar/index";
    }
```

前端代码：

```
<form action="bar/action11" method="post">
    <p>
        <label>爱好：</label> 
        <input type="checkbox" value="15" name="id" />阅读
         <input type="checkbox" value="20" name="id" />上网
         <input type="checkbox" value="73" name="id" />电游
    </p>
    <button>提交</button>
</form>
```

@RequestParam("id")是必须的，因为页面中的表单name的名称为id，所有服务器在收集数据时应该使用id页非ids，如果同名则可以省去。

##### （3）@RequestBody

![](https://img2018.cnblogs.com/blog/63651/201810/63651-20181028094933789-873088952.png)

```
ResponseBody 表示该方法的返回结果直接写入 HTTP response body 中，一般在异步获取数据时使用【也就是AJAX】，在使用 @RequestMapping后，返回值通常解析为跳转路径，但是加上 @ResponseBody 后返回结果不会被解析为跳转路径，而是直接写入 HTTP response body 中。 比如异步获取 json 数据，加上 @ResponseBody 后，会直接返回 json 数据。
```

#### 3，重定向与Flash属性

在一个请求处理方法Action中如果返回结果为“index”字符则表示转发到视图index，有时候我们需要重定向，则可以在返回的结果前加上一个前缀“redirect:”，可以重定向到一个指定的页面也可以是另一个action

```
    @RequestMapping("/action3")
    public String action3(Model model) {
        model.addAttribute("message", "hello");
        return "redirect:action2";
    }
```

#### 4，转发

str=”forward : 路径” 　　　　　　  请求转发到一个页面中
str=”forward : controller的映射” 　请求转发到一个controller方法中

```
  //11.转发
    @RequestMapping("/act11")
    public String act11(Model model){
        return "hi";
    }

    //12.转发
    @RequestMapping("/act12")
    public String act12(Model model){
        model.addAttribute("msg","act12");
        return "forward:act11";
    }
```

#### 5，ModelAttribute模型特性

ModelAttribute可以应用在方法参数上或方法上，他的作用主要是当注解在方法中时会将注解的参数对象添加到Model中；当注解在请求处理方法Action上时会将该方法变成一个非请求处理的方法，但其它Action被调用时会首先调用该方法。



##### （1）注解在参数上

```
    @RequestMapping("/action6")
    public String action6(Model model, @ModelAttribute(name = "product", binding = true) Product entity) {
        model.addAttribute("message", model.containsAttribute("product") + "<br/>" + entity);
        return "foo/index";
    }
```

其实不使用@ModelAttribute我也样可以完成参数与对象间的自动映射，但使用注解可以设置更多详细内容，如名称，是否绑定等。

##### （2）注解在方法上

用于标注一个非请求处理方法，通俗说就是一个非Action，普通方法。如果一个控制器类有多个请求处理方法，以及一个有@ModelAttribute注解的方法，则在调用其它Action时会先调用非请求处理的Action

```
    @RequestMapping("/action7")
    public String action7(Model model) {
        Map<String, Object> map = model.asMap();
        for (String key : map.keySet()) {
            System.out.println(key + "：" + map.get(key));
        }
        return "foo/index";
    }
```

### 二，Action返回值类型

#### 1，视图中url问题

```
  @RequestMapping("/action5")
    public String action5(Model model) {
        return "foo/action5";
    }
```

#### 2，返回值为String

##### （1）String作为视图名称

默认如果action返回String，此时的String为视图名称，会去视图解析器的设定的目录下查找，查找的规则是：URL= prefix前缀+视图名称 +suffix后缀组成

```
  @RequestMapping("/action31")
    public String action31(Model model)
    {
        model.addAttribute("message","action31");
        return "bar/action31";
    }
```

##### （2）String作为内容输出

如果方法声明了注解@ResponseBody ，将内容或对象作为 HTTP 响应正文返回，并调用适合HttpMessageConverter的Adapter转换对象，写入输出流。些时的String不再是路径而是内容，示例脚本如下：

```
    @RequestMapping("/action32")
    @ResponseBody
    public String action32()
    {
        return "not <b>path</b>,but <b>content</b>";
    }
```

##### （3）返回值为ModelAndView

在旧的Spring MVC中ModelAndView使用频率非常高，它可以同时指定须返回的模型与视图对象或名称



### 三，Spring MVC乱码解决方法

#### 1，页面编码

```
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<meta http-equiv="Content-Type" content="text/html;charset=UTF-8"/>
```

#### 2，URL中的乱码

改tomcat中server.xml中Connector的port=“8080”，加上一个 URIEncoding=”utf-8”

![](https://images2018.cnblogs.com/blog/63651/201803/63651-20180318144631921-1732501337.png)

#### 3，配置过滤器，指定所有请求的编码

##### （1）配置spring的编码过滤器

为了防止spring中post方式提交的时候中文乱码，方法：修改web.xml文件，添加spring的编码过滤器

```
 <filter>
    <filter-name>CharacterEncodingFilter</filter-name>
    <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
    <init-param>
      <param-name>encoding</param-name>
      <param-value>utf-8</param-value>
    </init-param>
  </filter>
  <filter-mapping>
    <filter-name>CharacterEncodingFilter</filter-name>
    <url-pattern>/*</url-pattern>
  </filter-mapping>
```

##### （2）配置编码过滤器

先创建filter类，再修改web.xml文件，注意的是放在spring的编码过滤器之后

filter类

```
public class EncoidingFilter implements Filter {

    private String encoding="";
    @Override
    public void destroy() {

    }
    
    //过滤方法  是否往下执行
    @Override
    public void doFilter(ServletRequest arg0, ServletResponse arg1, FilterChain chain)
            throws IOException, ServletException {
        HttpServletRequest request=(HttpServletRequest)arg0;
        HttpServletResponse response=(HttpServletResponse)arg1;
        
        request.setCharacterEncoding(encoding);
        response.setCharacterEncoding(encoding);

        //过滤通行证
        chain.doFilter(request, response);
    }

    //根据web.xml文件的配置进行初始化  
    @Override
    public void init(FilterConfig arg0) throws ServletException {
        this.encoding = arg0.getInitParameter("Encoding");     
    }
}
```

修改web.xml

```
<!-- 配置编码过滤 -->
   <filter>
    <filter-name>EncoidingFilter</filter-name>
    <filter-class>com.qiyuan.filter.EncoidingFilter</filter-class>
    
    <init-param>
       <param-name>Encoding</param-name>
       <param-value>utf-8</param-value>
    </init-param>
  </filter>
  
  <filter-mapping>
       <filter-name>EncoidingFilter</filter-name>
       <url-pattern>/*</url-pattern>
  </filter-mapping> 
```

