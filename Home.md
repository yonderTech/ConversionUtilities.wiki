Welcome to the ConversionUtilities wiki!

EntityMapperService

The service handles conversion of an object (clones it actually) to another type, even if IConvertible is not implemented.

`Model.A a = new Model.A()`
                `{`
                    `Id = Guid.NewGuid(),`
                    `Id2 = Guid.NewGuid(),`
                    `Prop1 = "Hello",`
                    `Bs = new List<Model.B>`
                  `{`
                      `new Model.B`
                      `{`
                           `Name = "B1",`
                           `C = new Model.C`
                           `{`
                                `ThingType = Model.ThingType.Hard,`
                                 `Label = "C1"`
                           `},`
                           `As = new List<Model.A>`
                           `{`
                              `new Model.A`
                              `{`
                                   `Prop1 = "asdad",`
                                    `Bs = new List<Model.B>`
                                    `{`
                                        `new Model.B`
                                        `{`
                                             `Name = "B1-2"`
                                        `}`
                                    `}`
                              `}`
                           `}`
                      `},`
                      `new Model.B`
                      `{`
                           `Name = "B2",`
                           `C = new Model.C`
                           `{`
                                `ThingType = Model.ThingType.Cold,`
                                 `Label = "C2"`
                           `},`
                           `As = new List<Model.A>`
                           `{`
                              `new Model.A`
                              `{`
                                   `Prop1 = "67567757",`
                                    `Bs = new List<Model.B>`
                                    `{`
                                        `new Model.B`
                                        `{`
                                             `Name = "B2-2"`
                                        `}`
                                    `}`
                              `}`
                           `}`
                      `}`
                  `}`
                `};`

`EntityMappingService entityMappingService = new EntityMappingService();`

 
