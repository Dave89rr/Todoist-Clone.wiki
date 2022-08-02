Goal Shape for finished Project

```const state = {
  session: {
    user: {
      userId,
      username,
    },
  },
  projects: {
    id: {
      id,
      name,
      color,
      view,
      ownerId,
    },
  },
  sections: {
    id: {
      id,
      ownerId,
      name,
      position,
      projectId,
      open,
    },
  },
  tasks: {
    id: {
      id,
      ownerId,
      name,
      description,
      position,
      sectionId,
      priority,
      due_date,
    },
  },
  comments: {
    id: {
      id,
      content,
      ownerId,
    },
  },
  ProjectMembership: {
    id: {
      id,
      projectId,
      ownerId,
    },
  },
};
```