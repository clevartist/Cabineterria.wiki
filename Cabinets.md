`class CabinetModel(models.Model):
    name = models.CharField(max_length=100)
    description = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    parent = models.ForeignKey('self', null=True, blank=True, on_delete=models.CASCADE, related_name='children')
    owner = models.ForeignKey(User, on_delete=models.CASCADE, null=True, blank=True)
    requires_questions = models.BooleanField(default=False)
    requires_questions_remember = models.BooleanField(default=False)

    def __str__(self):
        return self.name

    def get_children_recursive(self):
        result = {
            'id': self.id,
            'name': self.name,
            'description': self.description,
            'created_at': self.created_at,
            'updated_at': self.updated_at,
            'children': []
        }

        for child in self.children.all():
            result['children'].append(child.get_children_recursive())
        return result

    def get_path(self):
        # Generate cabinet URL path from hierarchy
        path = []
        current = self
        while current:
            path.insert(0, current.name)
            current = current.parent
        return '/'.join(path)
`class CabinetModel(models.Model):
    name = models.CharField(max_length=100)
    description = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    parent = models.ForeignKey('self', null=True, blank=True, on_delete=models.CASCADE, related_name='children')
    owner = models.ForeignKey(User, on_delete=models.CASCADE, null=True, blank=True)
    requires_questions = models.BooleanField(default=False)
    requires_questions_remember = models.BooleanField(default=False)

    def __str__(self):
        return self.name

    def get_children_recursive(self):
        result = {
            'id': self.id,
            'name': self.name,
            'description': self.description,
            'created_at': self.created_at,
            'updated_at': self.updated_at,
            'children': []
        }

        for child in self.children.all():
            result['children'].append(child.get_children_recursive())
        return result

    def get_path(self):
        # Generate cabinet URL path from hierarchy
        path = []
        current = self
        while current:
            path.insert(0, current.name)
            current = current.parent
        return '/'.join(path)
