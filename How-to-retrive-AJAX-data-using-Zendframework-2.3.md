A real web App needs to exchange data using Ajax. It's the fastest way to load small blocks of code without reloading pages many times. I was reading as many tutorials and blog pages on Ajax + Zf2, and got as confused as it was posible. So, after many hours working around I got a simple but effective way to have ajax working on my "skeleton" learning application.   
I'll publish my "way" in order to help others to save time.

First step: Create a route and register a controller to direct all (or almost all) your ajax calls (tutorials said 1 route, perhaps a controller, and at least 1 action for each request ... I think thats the best way to waste time and coding)  
In your module.config.php file:
    `// Register the controller as invokable `
    `return [ // the return array in module.config.php`
        `'controllers' => [`
            `'invokables' => [`
                `// ... other cotrollers declarations,`
                `'myModule\Controller\Ajax' => 'myModule\Controller\AjaxController',`
            `],`
            `// factories, etc. ...,`
        `],`
        `'router' => [`
            `'routes' => [`
                `// ... your routes,`
                `'ayaxresponser' => [`
                    `'type'    => 'segment',`
                    `'options' => [`
                        `'route' => '/mytools/ajax[/:action][/:garbage]',`
                        `// :action to mask posible acctions you need to add`
                        `// :garbage to add a like timestamp string to break cache if needed`
                        `'defaults' => [`
                            `'controller' => 'myModule\Controller\Ajax',`
                            `'action'     => 'index'                        `
                        `]`
                    `], // options`
                    `'may_terminate' => true,`
                    `'child_routes'  => [`
                        `// a dumie route to have / terminated calls`
                        `'ajaxslashroutes' => [ `
                            `'type' => 'literal', `
                            `'options' => [ `
                                `'route' => '/', `
                                `'defaults' => [`
                                    `'controller' => 'myModule\Controller\Ajax', `
                                    `'action' => 'index' `
                                `] `
                            `]`
                        `], // slashroutes`
                    `] // child_routes`
                `], // ayaxresponser`
            `], // routes`
        `] // router`
        `// view and other config keys,`
    `];`
