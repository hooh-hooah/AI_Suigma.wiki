
                //currentMesh.RecalculateNormals();
                /*
                int vertexCount = currentMesh.vertexCount;
                int blendShapeCount = currentMesh.blendShapeCount;
                Mesh newMesh = UnityEngine.Object.Instantiate(meshSource.sharedMesh);
                newMesh.ClearBlendShapes();
                // reform fucking meshes

                for (int i = 0; i < blendShapeCount; i++)
                {
                    string name = currentMesh.GetBlendShapeName(i);
                    int frameCount = currentMesh.GetBlendShapeFrameCount(i);
                    Vector3[] deltaVertices = new Vector3[vertexCount];
                    Vector3[] deltaNormals = new Vector3[vertexCount];
                    Vector3[] deltaTangents = new Vector3[vertexCount];

                    float weight = 0;
                    for (int j = 0; j < frameCount; j++)
                    {
                        currentMesh.GetBlendShapeFrameVertices(i, j, deltaVertices, deltaNormals, deltaTangents);

                        for (int r = 0; r < vertexCount; r++)
                        {
                            if (true || (r > 3510 && r < 3650))
                            {
                                if (deltaVertices[r] != null && deltaVertices[r].y != 0)
                                {
                                    deltaVertices[r] = deltaVertices[r] * 20;
                                }
                            }
                        }
                        weight = currentMesh.GetBlendShapeFrameWeight(i, j);
                    }

                    newMesh.AddBlendShapeFrame(name, weight, deltaVertices, deltaNormals, deltaTangents);
                }

                meshSource.sharedMesh = newMesh;
                */